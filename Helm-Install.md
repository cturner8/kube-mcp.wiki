The recommended deployment method is using helm.

Both the application container image and helm chart are published to the GitHub package registry:

- [ghcr.io/cturner8/kube-mcp](https://github.com/cturner8/kube-mcp/pkgs/container/kube-mcp): MCP container image
- [ghcr.io/cturner8/kube-mcp-chart](https://github.com/cturner8/kube-mcp/pkgs/container/kube-mcp-chart): Kubernetes deployment chart

## Quickstart

While the helm chart can be installed without any custom values, it is recommended to at least specify MCP configuration options.

First, create a `values.yml` file. For example:

```yaml
mcp:
  baseUrl: "https://mcp.cturner.xyz"
  oidc:
    issuerUrl: "https://auth.cturner.xyz"
    clientId: "00000000-0000-0000-0000-000000000000"

ingress:
  enabled: true
  hosts:
    - host: mcp.cturner.xyz
```

Install the chart using helm:

```sh
helm install \
    kube-mcp \
    oci://ghcr.io/cturner8/kube-mcp-chart \
    -f values.yml
```

See [Configuration Options](https://github.com/cturner8/kube-mcp/wiki/Configuration-Options) for all available values options.
