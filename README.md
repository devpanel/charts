# DevPanel Helm Charts

This is the official Helm Charts repository for installing DevPanel on Kubernetes.

## Setup

```bash
helm repo add devpanel http://charts.devpanel.com;
helm repo update

# Helm 3
helm repo add devpanel https://charts.devpanel.com
helm install devpanel/basic-hpa --generate-name
```

## Third-party charts

`charts/app-template` is [app-template](https://github.com/bjw-s-labs/helm-charts) 5.4.0 by bjw-s-labs (Apache 2.0), copied as published from
`oci://ghcr.io/bjw-s-labs/helm/app-template` (package digest
`sha256:40269a78a91c82d942218a170e0f45060623566284e265e03562506287a884c1`).
Do not edit it: replace the whole folder with a newer release. It needs Kubernetes 1.28 or newer.

## License

<!-- Keep full URL links to repo files because this README syncs from master to main.  -->
[Apache 2.0 License](https://github.com/devpanel/charts/blob/main/LICENSE).
