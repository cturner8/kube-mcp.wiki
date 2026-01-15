# Development Environment

This guide helps you set up a reliable development environment for kube-mcp. You can use the provided devcontainers or set things up manually.

## Requirements

**Required**

- Go 1.25.x
- Docker (or Podman) with BuildKit enabled
- A Kubernetes cluster for development (kind, minikube, k3d, or remote)
- Git

**Optional but recommended**

- kubectl (tested with 1.29+)
- Helm 3.x
- VS Code + Dev Containers extension
- k9s (already included in the devcontainers)

## Quickstart: devcontainer

Two devcontainer variants are provided under the `.devcontainer` directory:

- `k8s`:
  - kubectl
  - helm
  - k9s
  - connect to an existing cluster (no embedded Minikube).
- `minikube`:
  - kubectl
  - helm
  - k9s
  - minikube
  - docker-in-docker
  - boots a local Minikube inside the container with dashboard, metrics-server, and ingress enabled.

Steps (VS Code):

1. Install Docker and the “Dev Containers” extension.
2. Open the repo folder in VS Code, then **Reopen in Container** either from the Command Palette or the Remote Icon in bottom left corner.
3. Choose the variant you want (`minikube` or `k8s`).
   - `minikube` will run `minikube start --addons=dashboard,metrics-server,ingress` on start.
4. Ports `8000`/`8080`/`8443` are forwarded by default; adjust as needed in the devcontainer config.

## Manual environment setup

1. Install prerequisites
   - Go 1.25.x
   - Docker/Podman
   - kubectl
   - Helm
   - preferred local cluster tool (kind/minikube/k3d).
2. Clone the repository
   ```bash
   git clone https://github.com/cturner8/kube-mcp.git
   cd kube-mcp
   ```
3. Fetch Go dependencies and run a quick check
   ```bash
   cd api
   go mod download
   go build .
   ```
4. (Optional) Lint Helm charts
   ```bash
   helm lint charts/kube-mcp
   ```
5. Ensure your kubeconfig points to the dev cluster you plan to use
   ```bash
   kubectl config get-contexts
   kubectl config use-context <your-dev-context>
   ```

## Configuration for local development

The server reads configuration from flags or environment variables. Key settings (required):

- `KUBE_MCP_BASE_URL` (required) – base URL the app is accessed from.
- `KUBE_MCP_OIDC_ISSUER_URL` (required) – OIDC issuer.
- `KUBE_MCP_OIDC_CLIENT_ID` (required) – client ID.

Additional optional settings:

- `KUBE_MCP_ALLOWED_ORIGINS` – comma-separated CORS origins.
- `KUBE_MCP_PORT` – defaults to 9000.
- `KUBE_MCP_LOG_LEVEL` – debug|info|warn|error (default info).
- `KUBE_MCP_ALLOWED_TOOLS` / `KUBE_MCP_DISALLOWED_TOOLS` – comma-separated allow/deny lists (only one may be set).
- `KUBE_MCP_OIDC_SCOPES` – comma-separated scopes (default: openid).
- `KUBE_MCP_OIDC_SIGNING_METHOD` – HS256 or RS256.

## Run the API locally (out of cluster)

```bash
cd kube-mcp/api
go run . \
  --base-url "http://localhost:9000" \
  --oidc-issuer-url "https://auth.localhost:8443" \
  --oidc-client-id "00000000-0000-0000-0000-000000000000" \
  --out-of-cluster \
```

- By default the kubeconfig is loaded from `$HOME/.kube/config`, use the `--kubeconfig` flag to use a different kubeconfig.
- Add `--allowed-tools` or `--disallowed-tools` if you need to constrain tool access.
- Override the port with `--port` or `KUBE_MCP_PORT`.
- Add allowed origins if accessing from the browser (useful for MCP inspector).

## Verify your setup

- Go toolchain: `go version`
- Docker: `docker info`
- kubectl: `kubectl version --client --short`
- Helm: `helm version --short`
- Cluster reachable: `kubectl get nodes`

## Next steps

- Create a dev cluster: see **Create a dev cluster**.
- Interact with the API: see **Working with the MCP API**.
- Iterate on charts: see **Helm Development**.
