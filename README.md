# hafen-gitops

Desired state of the [Hafen](https://github.com/AhmedGhliss0/hafen) platform,
deployed by Argo CD (GitOps). **Nobody runs `kubectl apply` or `helm install`
for anything in here**: change git, Argo CD makes the cluster match.

Why a separate repo: app commits and deployment state have separate histories,
and CI's tag-bump commits here can't retrigger the app pipeline
([ADR-0001](https://github.com/AhmedGhliss0/hafen/blob/main/docs/adr/0001-monorepo.md)).

## Layout

| Path | Contents |
|---|---|
| `bootstrap/root.yaml` | The root Application ("app of apps"). Applied **once** by hand. |
| `apps/` | One Argo CD Application per component. The root app syncs this folder. |
| `envs/dev/<component>/` | Values files and plain manifests for the `dev` environment (the local kind cluster). |

## Components

| Application | Source | Namespace |
|---|---|---|
| `traefik` | Helm chart `traefik` 43.0.0 + `envs/dev/traefik/values.yaml` | `traefik` |
| `sealed-secrets` | Helm chart from git `bitnami-labs/sealed-secrets` v0.41.2 | `kube-system` |
| `postgres` | `envs/dev/postgres/` (StatefulSet, SealedSecret) | `hafen` |
| `hello-api` | Chart `deploy/helm/service` from the `hafen` repo + `envs/dev/hello-api/values.yaml` | `hafen` |

## How a new version gets deployed

1. A push to `main` in `hafen` builds and scans `ghcr.io/ahmedghliss0/hello-api:<sha>`.
2. CI commits `image.tag: <sha>` to `envs/dev/hello-api/values.yaml` here.
3. Argo CD notices the commit (polls every ~60 s) and rolls out the new image.

Rollback = `git revert` the tag commit.
