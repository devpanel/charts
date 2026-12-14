# Changes against upstream Hindsight chart 1.3.1

This chart is a copy of the upstream chart `helm/hindsight` (version 1.3.1) from the Hindsight repo.
Every file not listed here is byte-identical to upstream (upstream's line endings are LF).
Tests: `node --test hindsight-app/tests/render.test.js` in the DevPanel workspace.

## Why

Upstream installs open: the API accepts anyone, the web UI has no login, and the database password is the same
for every install. DevPanel puts many apps in one namespace, so each app must be locked, separate and removable.
The chart also runs no database of its own any more: each app uses the cluster's PostgreSQL (see below).

## Changes

- `Chart.yaml`: version is `1.3.1-devpanel.1` (appVersion unchanged, so image tags still default to 1.3.1).
- `values.yaml`:
  - `existingSecret` is now required and documented, with the four keys the Secret must hold
    (`HINDSIGHT_API_LLM_API_KEY`, `HINDSIGHT_API_TENANT_API_KEY`, `HINDSIGHT_CP_ACCESS_KEY`, `HINDSIGHT_API_DATABASE_URL`).
    Why: the platform creates the Secret per app; the chart must never hold secret values.
  - `api.secrets`, `worker.secrets` removed. Why: values are visible in `helm get values`; secrets come only from
    the Secret.
  - The whole `postgresql:` block (bundled database and `postgresql.external`) is removed, and there is no
    `databaseUrl` value. Why: PostgreSQL is removed from the chart. The cluster's PostgreSQL is used instead: the
    platform makes each app's own database and user (`pgsql-create-database.yml`), the agent playbook creates
    `vector` in it with the cluster's root login (stock PostgreSQL allows it only to a superuser), and Hindsight
    creates `pg_trgm` and `btree_gin` itself with the app's user. The database URL comes from the
    Secret and nowhere else, so it is never in the manifests or in `helm get values`.
- `templates/secret.yaml`: deleted. Why: the chart creates no Secret.
- `templates/validate.yaml`: new. Renders nothing; makes the render fail early when `existingSecret` is empty.
- `templates/_helpers.tpl`:
  - `hindsight.secretName` returns `existingSecret` and fails with a clear message when it is empty
    (upstream made up a name for a chart-managed Secret).
  - `hindsight.databaseUrl` is removed (the URL is read from the Secret, see the API and worker below).
- `templates/api-deployment.yaml`:
  - No `envFrom` of the whole Secret; single `secretKeyRef` entries instead.
  - Always sets `HINDSIGHT_API_TENANT_EXTENSION` to the ApiKeyTenantExtension, so every call needs
    `Authorization: Bearer <token>`. `api.env` cannot override the locked names.
  - Gets `HINDSIGHT_API_TENANT_API_KEY`, `HINDSIGHT_API_LLM_API_KEY` and `HINDSIGHT_API_DATABASE_URL` from the
    Secret (`secretKeyRef`), and `api.env` cannot override any of them nor set any key containing `DATABASE` (read or
    migration URL, connect hook, schema). No `POSTGRES_PASSWORD` variable any more.
  - The `checksum/secret` annotation is gone (no chart-managed Secret). A changed Secret needs a new pod template;
    the playbook adds the annotation `devpanel.com/secret-hash` to the values under `podAnnotations` (see below).
- `templates/controlplane-deployment.yaml`: no `envFrom`. Gets only `HINDSIGHT_CP_ACCESS_KEY` (turns the UI
  login on) and `HINDSIGHT_CP_DATAPLANE_API_KEY` (the API token, so the UI can call the API). It gets neither the
  LLM key nor the database URL. Same `checksum/secret` removal.
- `templates/worker-statefulset.yaml`: same treatment as the API (no `envFrom`, single keys: LLM key and database
  URL; neither `worker.env` nor `api.env` can set any key containing `DATABASE`). The worker stays off by default.
- `templates/postgresql-statefulset.yaml`, `templates/postgresql-service.yaml`: deleted. PostgreSQL is removed from
  the chart; the cluster's PostgreSQL is used.
- `templates/networkpolicy.yaml`: deleted. Its only rule fenced the bundled PostgreSQL pods; with no such pods there
  is nothing for it to select, and it had no rule for the API or the UI.
- `values.yaml` `api.startupProbe`: on by default (`/health/live`, 30 x 10 s, five minutes). Why: the API took
  100 s to become healthy in a local run of 1.3.1, and the liveness probe alone restarts the pod after about 60 s.
  The control plane has none: it answered 1.5 s after start in three local runs.
- `README.md`: the `api.startupProbe` row shows the new default.

## Same as upstream on purpose

- Worker and both TEI components are off by default.
- Ingress and Gateway routes are off by default. DevPanel's values turn the chart's ingress on for the app's
  hostname (`/` to the control plane, `/v1` to the API).
- Resource names come from `fullnameOverride`. DevPanel's values set it to the application name, giving
  `<app>-api`, `<app>-control-plane`. Pod labels use the release name, so two apps never
  select each other's pods.
- `podAnnotations` is unchanged and already reaches the API, control plane and worker pods. The playbook puts a
  hash of the Secret's data there (`devpanel.com/secret-hash`), so a changed Secret changes the pod template and
  one `helm upgrade` rolls the pods.
