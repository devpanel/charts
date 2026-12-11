# Changes against upstream Hindsight chart 1.3.1

This chart is a copy of the upstream chart `helm/hindsight` (version 1.3.1) from the Hindsight repo.
Every file not listed here is byte-identical to upstream (upstream's line endings are LF).
Tests: `node --test hindsight-app/tests/render.test.js` in the DevPanel workspace.

## Why

Upstream installs open: the API accepts anyone, the web UI has no login, the database password is the same
for every install, nothing limits who may talk to the database, and the database volume stays after uninstall.
DevPanel puts many apps in one namespace, so each app must be locked, separate and removable.

## Changes

- `Chart.yaml`: version is `1.3.1-devpanel.1` (appVersion unchanged, so image tags still default to 1.3.1).
- `values.yaml`:
  - `existingSecret` is now required and documented, with the four keys the Secret must hold
    (`HINDSIGHT_API_LLM_API_KEY`, `HINDSIGHT_API_TENANT_API_KEY`, `HINDSIGHT_CP_ACCESS_KEY`, `POSTGRES_PASSWORD`).
    Why: the platform creates the Secret per app; the chart must never hold secret values.
  - `api.secrets`, `worker.secrets` removed and `postgresql.auth.password` removed. Why: values are visible in
    `helm get values`; secrets come only from the Secret.
  - Database image is `pgvector/pgvector:pg18` instead of `ankane/pgvector:latest`. Why: a fixed major version instead of `latest` (a tag, not a digest: it still moves within PostgreSQL 18; use a digest for production); this is
    the image and major version used by upstream's own docker-compose (`docker/docker-compose/external-pg`).
    `ankane/pgvector` is the old name of the same project and `latest` changes under us.
- `templates/secret.yaml`: deleted. Why: the chart creates no Secret.
- `templates/validate.yaml`: new. Renders nothing; makes the render fail early when `existingSecret` is empty.
- `templates/_helpers.tpl`:
  - `hindsight.secretName` returns `existingSecret` and fails with a clear message when it is empty
    (upstream made up a name for a chart-managed Secret).
  - `hindsight.databaseUrl` writes `$(POSTGRES_PASSWORD)` in place of the password, so the password is not in the manifest.
- `templates/api-deployment.yaml`:
  - No `envFrom` of the whole Secret; single `secretKeyRef` entries instead.
  - Always sets `HINDSIGHT_API_TENANT_EXTENSION` to the ApiKeyTenantExtension, so every call needs
    `Authorization: Bearer <token>`. `api.env` cannot override the locked names.
  - Gets `HINDSIGHT_API_TENANT_API_KEY`, `HINDSIGHT_API_LLM_API_KEY` and `POSTGRES_PASSWORD` from the Secret.
  - The `checksum/secret` annotation is gone (no chart-managed Secret). A changed Secret needs a new pod template;
    the playbook adds the annotation `devpanel.com/secret-hash` to the values under `podAnnotations` (see below).
- `templates/controlplane-deployment.yaml`: no `envFrom`. Gets only `HINDSIGHT_CP_ACCESS_KEY` (turns the UI
  login on) and `HINDSIGHT_CP_DATAPLANE_API_KEY` (the API token, so the UI can call the API). It gets neither the
  LLM key nor the database password. Same `checksum/secret` removal.
- `templates/worker-statefulset.yaml`: same treatment as the API (no `envFrom`, single keys: LLM key and database
  password). The worker stays off by default.
- `templates/postgresql-statefulset.yaml`: password from the Secret instead of a literal value;
  `persistentVolumeClaimRetentionPolicy.whenDeleted: Delete`, so deleting the release deletes the volume claim
  (needs Kubernetes 1.27 or newer to take effect; older versions ignore it).
- `templates/networkpolicy.yaml`: new. Only this release's API pods (and its worker pods when the worker is on)
  may reach this release's PostgreSQL pods on port 5432. Needs a network plugin that enforces NetworkPolicy.
- `values.yaml` `api.startupProbe`: on by default (`/health/live`, 30 x 10 s, five minutes). Why: the API took
  100 s to become healthy in a local run of 1.3.1, and the liveness probe alone restarts the pod after about 60 s.
  The control plane has none: it answered 1.5 s after start in three local runs.
- `README.md`: the `api.startupProbe` row shows the new default.

## Same as upstream on purpose

- Worker and both TEI components are off by default.
- Ingress and Gateway routes are off by default. DevPanel's values turn the chart's ingress on for the app's
  hostname (`/` to the control plane, `/v1` to the API).
- Resource names come from `fullnameOverride`. DevPanel's values set it to the application name, giving
  `<app>-api`, `<app>-control-plane`, `<app>-postgresql`. Pod labels use the release name, so two apps never
  select each other's pods.
- `podAnnotations` is unchanged and already reaches the API, control plane and worker pods. The playbook puts a
  hash of the Secret's data there (`devpanel.com/secret-hash`), so a changed Secret changes the pod template and
  one `helm upgrade` rolls the pods.
