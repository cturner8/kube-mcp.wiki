## Run the MCP API

```sh
# Switch to the API directory
cd api
# Install dependencies (if not already present)
go mod tidy
# Set required env variables
## Public URL of the MCP server
export KUBE_MCP_BASE_URL=""
## URL of your OIDC Issuer. For local dev, can be https://auth.localhost:8443
export KUBE_MCP_OIDC_ISSUER_URL=""
## Client ID of your Kube MCP OAuth Client
export KUBE_MCP_OIDC_CLIENT_ID=""
# or provide required config as cli flag
go run . --base-url "" --oidc-issuer-url "" --oidc-client-id ""
# Start the server in out of cluster mode
go run . --out-of-cluster
# Start the server with allowed origins (useful for debugging with inspector, which does not send PRM requests over proxy mode)
go run . --allowed-origins http://localhost:6274
```
