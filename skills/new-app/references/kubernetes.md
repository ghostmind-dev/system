# Service folder on Kubernetes (the default)

Most apps run on Kubernetes in both environments: the k3s cluster on Hetzner in prod, and the dev cluster in dev: the one that runs the shared dev services, reached through the current kube and Docker contexts. No skill and no file names it (Dev machines, below). The image and `.env.schema` are the app; the files below are a thin wrapper around them. Copy from the reference and rename:

- **`/Volumes/Projects/portal`** (`portal/` = the ui, `tunnel/`): the full pattern, prod and dev, no Compose.
- **`/Volumes/Projects/tags`** (db, city, mcp, native, tunnel): several apps in one project, with one shared `k8s/dev-setup.sh` at the project root.
- **`/Volumes/Projects/users`**: a shared service that stays up in dev (`start` routine) with its own dev database.
- **`/Volumes/Projects/ghostmind/admin`**: stateful (SQLite on a volume), reachable on the tailnet only through Tailscale Serve.

```
<app>/
  .env.schema                  committed; pointers only
  app/                         source
  docker/  Dockerfile  entrypoint.sh       same image for dev and prod (docker.md)
  k8s/     <app>.yaml  <app>.dev.yaml      prod and dev manifests
  skaffold.yaml                dev: build, deploy to the dev cluster, sync, logs
  .dockerignore                node_modules, .next, dist (required, see below)
  meta.json                    routines dev, dev_keep, delete (and start), workspace tab
```

The dev pre-deploy hook (`k8s/dev-setup.sh` at the project root, shared by the apps; or inline in `skaffold.yaml` when only the namespace is needed) is described below. There is no `compose.*.yaml` and no AppRole login for a Kubernetes app.

## Rules

- **The app stays portable.** It works from its image and `.env.schema` alone. No app depends on a Kubernetes feature to work, and it reaches other services only through an address stored in Vault or the schema, never a hardcoded cluster name.
- **Service names keep the container convention:** `<project>-<app>` on the app's port (`http://portal-ui:5096`), identical in dev and prod. One project = one namespace, named after the project.
- **Prod changes only through a merge to main.** No `kubectl apply`, `edit` or `exec` against prod to change an app. Read-only checks (status, logs) are fine.
- **`.dockerignore` is required** and excludes `node_modules`, `.next` and `dist`. Without it the Mac's `node_modules` is copied into the Linux image and hides the image's own. An image that installs no dependencies (cloudflared, Hasura) doesn't need one.
- **A project with a `shared/` folder builds from the repo root** (potion, tags): TypeScript used by several backends lives in `shared/pure` and `shared/server` at the root and is imported through a `@shared/*` alias. Those apps set skaffold `context: ..` with `dockerfile: <app>/docker/Dockerfile`, list `shared/**` and `<app>/app/src/**` under `sync.infer`, use `context: .` in CI, and share ONE root `.dockerignore`; the Dockerfile copies `shared` next to the app so the image mirrors the repo. Changing `context` in a `skaffold.yaml` is not picked up by a running `skaffold dev`: stop it and start it again.
- **An app that uses a package kept in the same repo** (block: `mcp` and `ui` use `lib/app`, the npm package the product is about) pins the published version, like any app, and runs the package as it is on disk in dev. It builds from the repo root (`context: ..`, the root `.dockerignore`); its Dockerfile copies `lib/app` to the place it has in the repo and, in any image built without `APP_ENV=prod` (the deploy passes it), replaces the npm copy with a link to it after `npm install`; `lib/app/src/**` is under `sync.infer`. An edit to the package then reaches the dev app like an edit to the app, and prod only gets it once it is published and the pin raised. The Mac's tests link it the same way (`mcp/scripts/test.sh`). Vite needs `server.fs.allow` to reach outside the app's folder, and does not watch it: block's `vite.config.ts` watches `lib/` and sends its files whole every time, or a page keeps an old copy (`does not provide an export named …`). Reference: `/Volumes/Projects/block/ui` (`docker/Dockerfile`, `vite.config.ts`). Before 2026-10-18 block used a `file:` dependency in every environment; a pin with a dev link replaced it.
- **An app that uses a package kept in another repo, live while both are changed**: the app depends on the published version, and a `<PACKAGE>_SOURCE=npm|local` variable in its schema (default `npm`) switches its dev to the package's working copy. The pod cannot read the Mac's disk: its node is often another machine, so a `hostPath` mount is empty there. Local mode instead builds the package and copies its `dist/` into a gitignored folder inside the app's synced source (`app/src/<package>-local`), from a routine that watches the package (`colors_local`); Skaffold syncs that folder like the app's own code and the bundler aliases the package name to it when the folder exists (Turbopack `resolveAlias`, with a `*` entry for subpaths). A bundler that runs on the Mac (Vite, Metro) aliases straight to the package's `dist/` and watches its folder (Metro `watchFolders`). Local mode never reaches a release build: publish and CI install from npm. No app uses it today: Potion did for `@ghostmind-dev/colors`, removed 2026-10-17 (`git log --grep colors-local` in `/Volumes/Projects/potion` holds the scripts). An edit in the package then shows in the running app in about ten seconds, without a publish.
- **Never put a `Namespace` object in an app's files.** CI isn't allowed to create namespaces, and Skaffold would delete a shared namespace on Ctrl-C. The pre-deploy hook creates it.
- **No file names a cluster.** `skaffold.yaml` has no `deploy.kubeContext`: `skaffold dev` deploys to the current kube context and builds on the current Docker context, which must be the same machine (Dev machines, below).

## Prod manifest: `k8s/<app>.yaml`

A `ServiceAccount` (when the app reads Vault), a `Deployment` and a `Service`. CI replaces `image: IMAGE` with the built digest. The parts that matter, from `portal/tunnel/k8s/tunnel.yaml` and `tags/city/k8s/city.yaml`:

```yaml
spec:
  replicas: 2
  template:
    spec:
      serviceAccountName: <app>
      imagePullSecrets: [{ name: ghcr }]
      topologySpreadConstraints:      # the two copies on different servers
        - { maxSkew: 1, topologyKey: kubernetes.io/hostname, whenUnsatisfiable: ScheduleAnyway, labelSelector: { matchLabels: { app: <app> } } }
      containers:
        - name: <app>
          image: IMAGE
          env:
            - { name: APP_ENV, value: prod }
            - { name: VAULT_ADDR, value: "http://10.0.0.7:8200" }    # Vault over the Hetzner private network
            - { name: VAULT_JWT_ROLE, value: <project>-<app> }
            - { name: HOME, value: /tmp }
          ports: [{ name: http, containerPort: <port> }]
          volumeMounts:
            - { name: vault-token, mountPath: /var/run/secrets/vault, readOnly: true }
            - { name: tmp, mountPath: /tmp }
          securityContext: { readOnlyRootFilesystem: true, allowPrivilegeEscalation: false, capabilities: { drop: [ALL] } }
          resources: { requests: { cpu: 10m, memory: 48Mi }, limits: { memory: 192Mi } }
          readinessProbe: { httpGet: { path: /, port: http }, periodSeconds: 10 }
          livenessProbe:  { httpGet: { path: /, port: http }, periodSeconds: 20 }
      volumes:
        - name: vault-token
          projected: { sources: [ { serviceAccountToken: { audience: vault, expirationSeconds: 600, path: token } } ] }
        - { name: tmp, emptyDir: {} }
```

- An app with no secrets (a static ui) drops the service account, `VAULT_*` and the `vault-token` volume, and sets `automountServiceAccountToken: false`.
- The read-only root filesystem means anything the app writes needs a mounted `emptyDir` (`/tmp`, a framework cache such as `.next/cache`).
- Set memory limits from what the app uses, not from this example.

## Secrets in the pod: Vault login by service account

The pod's service-account token (audience `vault`, 10 minutes, mounted by Kubernetes) is traded for a Vault token at `auth/k8s`. Nothing secret is handed to the app, and varlock is still the entrypoint. The `secrets` skill has the schema lines; the Vault role is:

- name `<project>-<app>`, bound to `system:serviceaccount:<project>:<app>`, audience `vault`, policy `<project>-<app>`, bound to the private network (`10.0.0.0/24`), a 10-minute token. Compare with an existing one: `vault read auth/k8s/role/portal-tunnel`.
- Creating or changing a role or policy changes Vault: ask the user first.

## Dev manifest: `k8s/<app>.dev.yaml`

Same Deployment and Service names, one replica, `image: <project>-<app>` (the local image Skaffold builds), `APP_ENV=dev`, no hardening. An app that reads Vault logs in the way it does in prod, with its service-account token, at the dev clusters' own method `auth/k8s-dev` (role `dev`): `VAULT_ADDR` (`http://vault.tail0e3587.ts.net:8200`), `VAULT_JWT_PATH=k8s-dev`, `VAULT_JWT_ROLE=dev`, and the projected token mounted at `/var/run/secrets/vault` (audience `vault`, as in prod). Nothing is stored in the cluster, so nothing expires: after a reboot of the dev machine, or days without Skaffold, every pod logs in again by itself. Reference: `/Volumes/Projects/relay/api/k8s/api.dev.yaml`. **A remote MCP is the exception: `replicas: 2` in dev too**, because it must be stateless and one pod would hide a request that needs the pod before it (blocks.md → A remote MCP on the cluster is stateless).

**Shared things belong to no app.** The namespace and persistent volumes are created by a pre-deploy hook, not listed in one app's manifest, so stopping one app (Ctrl-C) never deletes what another uses.

## `skaffold.yaml`: one per app

```yaml
apiVersion: skaffold/v4beta13
kind: Config
metadata: { name: <app> }
build:
  local: { push: false }             # no registry: the cluster on the Docker host uses the image directly
  tagPolicy: { sha256: {} }
  artifacts:
    - image: <project>-<app>
      context: .
      docker: { dockerfile: docker/Dockerfile, buildArgs: { APP_ENV: dev } }
      sync:
        infer: [ "app/src/**", "app/public/**", "app/index.html" ]
manifests:
  rawYaml: [k8s/<app>.dev.yaml]
deploy:                              # no kubeContext: the current one (Dev machines, below)
  kubectl:
    hooks:
      before:
        - host: { command: ["bash", "../k8s/dev-setup.sh"] }   # the project's shared hook
portForward:
  - { resourceType: service, resourceName: <project>-<app>, namespace: <project>, port: <port>, localPort: <port> }
```

- **Hot reload is required.** `sync: infer` copies each edited file matching those patterns into the running container, at the path the Dockerfile's `COPY` lines give it, and the dev server (Vite, Next, nodemon…) reloads. A change outside the synced folders (`package.json`, the Dockerfile) rebuilds the image. List the source folders the dev server watches, and nothing that needs a rebuild.
- **Routines**, every Kubernetes app gets these in its `meta.json`, run in the app folder (one `skaffold dev` per app, each showing only its own logs):
  - `dev`: `skaffold dev --no-prune`. Ctrl-C removes the workload and keeps the image.
  - `dev_keep`: `skaffold dev --no-prune --cleanup=false`. Ctrl-C leaves the workload running.
  - `delete`: `skaffold delete`. Removes a workload left running; the image stays.
  - `start`: `skaffold run --no-prune`, detached, for an always-on shared service (the dev users service).
  There is no `prod` routine.
- **`localPort`** comes from the port registry in the `system` skill: it's a port on the Mac, so it must be unique across projects.

## `k8s/dev-setup.sh`: the pre-deploy hook

Runs before each Skaffold deploy, on the dev cluster Skaffold is deploying to (`kubectl --context "$SKAFFOLD_KUBE_CONTEXT"`); it refuses the prod context. Copy `tags/k8s/dev-setup.sh` (project root, shared by every app of the project). It:

1. creates the namespace (idempotent: `create --dry-run=client -o yaml | apply`);
2. creates any persistent volume claim the app keeps across runs;
It never creates a Vault token: dev pods log in by themselves (above). The role `dev` of `auth/k8s-dev` gives every service account of a dev cluster the `dev-session` policy, which reads dev paths only, never `…/prod`; it is made by `/Volumes/Projects/cluster/vault/dev-auth.sh <context>`, run again when a dev cluster is rebuilt or added. Never put a token in the cluster.

An app with no secrets and no volume only needs the namespace, as an inline hook (see `portal/portal/skaffold.yaml`).

## `k8s/remove.sh`: take the project off a dev cluster

The root `meta.json` has a `remove` routine (`bash k8s/remove.sh`). It deletes the project's namespace on the current kube context, and with it every app, Service, Secret and volume; it refuses the context `ghostmind`. Copy `tags/k8s/remove.sh`. The per-app `delete` routine removes one workload; `remove` clears the whole project, for example before moving it to another dev machine. A project lives on one dev cluster at a time: two would fight over the same dev tunnel.

## Shared users service

Apps that need users read `DB_USERS_ENDPOINT` from Vault like any other value; nothing in the app changes between environments.

- **Dev:** the users service on the dev cluster (users repo, `start` routine) at `http://state.users.svc.cluster.local:5090/v1/graphql`, stored in `ghostmind/global/users#DB_USERS_ENDPOINT`, on the dev database `users_state_local`. A new app gets dev users with no setup. Dev can never read the prod address (`dev-session` denies `…/prod`).
- **Prod:** the same Service name on port 5080, in `ghostmind/global/users/prod#DB_USERS_ENDPOINT`.

## Dev machines: the kube context and the Docker context travel together

Images are built with `push: false`: an image exists only on the Docker daemon that built it, and only the cluster on that same machine can run it. A dev machine is therefore a **pair**: the current kube context and the current Docker context reach the same machine (its Docker engine and its cluster), or the pods fail with `container … can't be pulled`.

**Only the current contexts are used.** Which cluster is current is the person's choice, set in `~/.kube/config` and `~/.docker/contexts`, per Mac. A dev routine, a script or a session uses the current pair as it is: it never switches a context and never names one, and **no file in a repo names a cluster**: `skaffold.yaml` has no `deploy.kubeContext`, scripts and manifests name no context (the one exception: a script that touches prod passes `--context ghostmind`). Before a dev routine, read `kubectl config current-context` and `docker context show`; when they are not the dev cluster's pair, say so to the person and stop, rather than switch.

**When the person switches, it must be seen to have worked.** `kubectl config use-context` answers `error: open ~/.kube/config.lock: file exists` when a `kubectl` that died left its lock behind, and the context stays where it was: every dev routine after that goes to the wrong cluster while the command line looks right. Read `kubectl config current-context` after switching. A lock that is empty and older than any running `kubectl` is removed by hand (`ls -la ~/.kube/config.lock`, then `rm`). This is how a project was deployed twice, once on the laptop's own cluster where its database could not start (block, 2026-10-13).

**A dev routine refuses the wrong cluster by asking it, not by its name.** `k8s/dev-setup.sh` runs before every deploy: for a product with a database or sign-in, it stops when the cluster has no shared Postgres (`kubectl -n db get service db-postgres`), before it makes the namespace. No file names a cluster, and nothing lands on a laptop by mistake. References: `/Volumes/Projects/block/k8s/dev-setup.sh`, `/Volumes/Projects/potion/k8s/dev-setup.sh`.

**Which cluster.** The shared dev services run on one cluster, the dev cluster: the users service and the shared Postgres. A product that signs people in or has a database therefore runs its dev there. Which machine that is, and the names of its contexts, are the person's own: no skill, no script and no file names them, and a dev routine checks it by asking the cluster (above). On a cluster without those services their names do not resolve, and the app fails at its first sign-in or query, not at start. Do not get around it with a Tailscale address in the project's own Vault path: the schema would then differ from every other product's.

**Do not `git stash` (or switch branch and back) in a repo whose `skaffold dev` is running.** It sees the files go back, then forward, and can build while they are back: its cache then holds the new files' hash against an image made from the old ones, and every later change answers `Found Locally` with that old image (the pod keeps the old `.env.schema`, so a new variable never arrives). To get out without restarting anything: change the content of a file the image depends on, then `touch` the app's `.env.schema`. To compare with the last commit, use `git worktree` or `git show`.

**Do not change the cluster under a running `skaffold dev`.** It reads `skaffold.yaml` again on every change and keeps the Docker daemon it started with: removing a `kubeContext` (or switching the kube context) while it runs sends the next deploy to the other cluster with an image that only the first machine has, and the pod fails with `can't be pulled`. Stop it, change, start it again; then delete the namespace it left on the wrong cluster (`bash k8s/remove.sh` on that context).

**One project on two machines.** The dev cluster is on one always-on machine. A laptop holds the source and runs `skaffold dev` against that cluster through its Docker context (the socket forward below). What follows was established with potion (2026-12-10):

- **Dev stays up without the laptop.** The dev URLs go through the tunnel on the cluster, so dev answers from anywhere, a phone included, while the laptop is closed. Nothing can change the pods then: no `skaffold dev` is watching.
- **To keep working while away, the project is also cloned on the always-on machine, at the same path** (`/Volumes/Projects/<project>`), and a Claude session runs there. `run projects` shows it as a second row with that machine in MACHINE (a Rex host: `rex hosts`).
- **Git is the only thing that moves code between the machines.** Never copy or sync a project folder (no `rsync`, no shared or cloud-synced folder): the two trees would differ from what git says, and the watchers of one would build the other's half-written files.
- **One machine at a time runs `skaffold dev` for a project.** Both deploy into the same namespace of the same cluster, and each replaces the other's pods with an image built from its own tree. Before starting a dev routine, look at the project's other row in `run projects --json --panes`: a pane running it there means it is stopped there first.
- **Leaving a machine:** commit and push everything (`system` rule 14), then close the workspace (`run workspace terminate <project>`). The pods stay when the panes ran `dev_keep` (`--cleanup=false`); plain `dev` removes them on the way out.
- **Arriving:** `git pull` first, then open the workspace. Pull before the watchers start, never under them: `skaffold dev` can build while the files are halfway, the same trap as `git stash` above.
- **What still needs the laptop:** anything with a native build, signing or a plugged-in device (an iOS build, a Mac app, loading a Chrome extension). Web, backends, the MCP and the JavaScript side of an Expo app can be done from the other machine.
- **A small fix that needs no running app** can be done by a cloud Claude session on the GitHub repo, with no machine at all. It cannot reach the dev cluster, so it proves nothing there.
- **Not proven yet:** starting a project's dev from the cluster's own machine, where the kube context is the local one and not a tailnet address. `potion/scripts/skaffold.sh` is written for it (a cluster on this machine takes this machine's Docker), but it has not been run there. Say so before relying on it.

**A throwaway container from a host script** (OpenTofu, a CLI image) runs on the current Docker engine too, which may be another machine: `docker run -v "$PWD/infra:/infra"` then mounts that machine's folder, which is empty, and Terraform answers `Error: No configuration files`. Send the files in on stdin and run every step in the same container: `tar -C infra -cf - . | docker run --rm -i --entrypoint sh <image> -c 'mkdir /w && cd /w && tar -xf - && tofu init … && tofu "$@"' tofu "$@"`. Reference: `/Volumes/Projects/format/bucket/scripts/tofu.sh`.

**A dev cluster on another machine, over Tailscale** (the kube context's server is the tailnet address). Its Docker daemon cannot be an `ssh://` context: Skaffold reads the context but its built-in Docker client cannot dial `ssh://`, and fails after `Checking cache` with `Cannot connect to the Docker daemon at ssh://<host>`, with or without `useDockerCLI`. Forward the remote socket over SSH to a local socket and point the Docker context at that:

```
mkdir -p ~/.docker/sockets
ssh -o StreamLocalBindUnlink=yes -o ExitOnForwardFailure=yes -fnNT \
  -L ~/.docker/sockets/<machine>.sock:<that machine's Docker socket> <ssh host>
docker context create <machine> --docker "host=unix://$HOME/.docker/sockets/<machine>.sock"
```

The forward is one `ssh` process: it dies with a reboot or a dropped tailnet link, and the Docker context fails until it is started again (a launchd agent with `KeepAlive` makes it permanent).

## Gotchas

- A bare `kubectl` hits whatever context is current, normally the dev cluster. Every script that touches prod passes `--context ghostmind`.
- When the dev machine's Docker engine is OrbStack: after it restarts, builds can fail with `proxy.orb.internal … i/o timeout` (`orb stop && orb start`), and it has the RAM it was given, so keep an eye on how many apps run at once.
- Hasura in a read-only container needs `emptyDir` volumes at `/root/.hasura` and `/hasura-project/seeds` for its CLI.

## Tunnel: straight to the Services, no Traefik

A cloudflared Deployment per project sends each hostname to its app's Service. Reference: `portal/tunnel` and `tags/tunnel`.

```yaml
# tunnel/config/ingress.prod.yaml
tunnel: <project>-prod
ingress:
  - hostname: <app>.ghostmind.dev
    service: http://<project>-ui:<port>
  - service: http_status:404
```

- **Both environments, from the first day.** `config/ingress.dev.yaml` and `ingress.prod.yaml`, `k8s/tunnel.dev.yaml` and `tunnel.yaml`, a `skaffold.yaml` and the `dev` routines like any app, and a workspace tab. The dev tunnel's credentials volume (`tunnel-creds`) is made by `k8s/dev-setup.sh`. A tunnel written for prod only fails `comply`.
- **Prod:** two replicas on different servers (two connectors), running the existing tunnel from **its own credentials JSON** in Vault (`ghostmind/project/<project>/tunnel/prod#TUNNEL_CREDENTIALS`), written to a RAM `emptyDir`. That credential can only run this one tunnel: no account certificate in prod, and no DNS rights.
- **Dev:** the `ghostmind.app` account certificate (`ghostmind/global/cloudflare#CLOUDFLARED_GHOSTMIND_APP`) creates the dev tunnel and routes DNS; its credentials JSON lives on a volume kept across runs.
- **Do not ask for a new hostname before the tunnel has made it.** A resolver that is asked first keeps the answer "no such name" for as long as the zone says (30 minutes on these zones), and the home router is one: the site is up, `curl` and the browser say it is not. Check with a public resolver (`dig +short <host> @1.1.1.1`, `curl --doh-url https://1.1.1.1/dns-query …`) and wait; flushing the Mac's cache changes nothing.
- **No Ingress and no Gateway for now.** The tunnel runs as 2 copies and sends each hostname straight to its Service. If the cluster ever consolidates onto one tunnel, use Gateway API, never classic Ingress (ingress-nginx is retired).
- **No Istio.** Isolate with NetworkPolicies (default deny), and add k3s WireGuard between nodes later.
- **One host carrying several services** (the `/mcp` and `/api` paths of the Domains rule): add `path:` to the ingress rules, most specific first, each pointing at its Service.

## Deploy

One workflow per project calls the reusable `_deploy-k8s.yaml` once per app, in dependency order (`needs:`). The `deploy` skill has the flow and the one-time project setup.
