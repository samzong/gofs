# gofs Helm chart

The chart runs one gofs Pod behind a ClusterIP Service. It mounts an empty directory at `/data` by default.
Anyone who can reach the Service can read the files. Use a claim that contains only public files.

## Install

From the repository root, select your Kubernetes context and namespace before installation.
For a smoke test, run these commands with Helm and kubectl.

```sh
helm install files ./charts/gofs --wait
kubectl port-forward service/gofs-files 8080:80
```

In another terminal, run `curl -f http://127.0.0.1:8080/readyz`. Expect HTTP 200.
Open <http://127.0.0.1:8080/> to see the empty directory. Press Ctrl+C to stop port forwarding.

To serve files, use an existing PersistentVolumeClaim in the same namespace.
The container runs as UID and GID 65532 and needs read access to the files.
Replace `public-files` with the claim name.

```sh
helm upgrade files ./charts/gofs --set-string existingClaim=public-files --wait
```

The Pod restarts during upgrades that change its configuration. The volume stays read-only, even with the advanced theme.
Run `helm uninstall files` to remove the Deployment and Service. Helm leaves the claim intact.

## Values

| Key | Default | Purpose |
| --- | --- | --- |
| `image.repository` | `ghcr.io/samzong/gofs` | Container image repository |
| `image.tag` | Empty | Use the chart's `appVersion` unless you specify a tag |
| `image.pullPolicy` | `IfNotPresent` | Kubernetes image pull policy |
| `service.port` | `80` | Service port that forwards to port 8000 |
| `existingClaim` | Empty | Mount this claim at `/data` instead of an empty directory |
| `config.theme` | `default` | Select `default` or `advanced` |
| `config.showHidden` | `false` | Include hidden files in listings |
| `config.enableWebdav` | `false` | Enable read-only WebDAV at `/dav` |
| `resources` | `{}` | Container resource requests and limits |

## Package

CI packages the chart for pull requests to `main` and pushes to `main`.
Download the `gofs-chart` artifact from the CI run and extract the archive.
Use the enclosed `.tgz` file in place of `./charts/gofs` in Helm commands.

To build the same package locally, run these commands from the repository root.

```sh
helm lint --strict charts/gofs
helm package charts/gofs
helm template files gofs-*.tgz
```
