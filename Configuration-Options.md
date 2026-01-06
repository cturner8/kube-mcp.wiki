## MCP Server Configuration

The MCP server can be customised via CLI flags or environment variables.

When using the chart deployment, these are added under the `mcp` block in the `values.yml` file.

### Core Configuration

Required values are marked in **bold**.

> All environment variables are prefixed with `KUBE_MCP_`. Chart values are nested within the `mcp` block (with the exception of "Port").

| Option                | Description                                                                                                                       | Default                                                   | Environment Variable  | CLI Flag              | Chart Key            |
| --------------------- | --------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------- | --------------------- | --------------------- | -------------------- |
| Hostname              | Hostname for the HTTP API to listen on.                                                                                           | -                                                         | `HOST`                | `host`                | `host`               |
| Port                  | Port for the HTTP API to listen on.                                                                                               | `9000`                                                    | `PORT`                | `port`                | ``                   |
| _**Base URL**_        | URL where the MCP server is externally accessible.                                                                                | -                                                         | `BASE_URL`            | `base-url`            | `baseUrl`            |
| _**OIDC Issuer URL**_ | URL of the OIDC Issuer to use for authentication.                                                                                 | -                                                         | `OIDC_ISSUER_URL`     | `oidc-issuer-url`     | `oidc.issuerUrl`     |
| _**OIDC Client ID**_  | ID of the OIDC Client to use for authentication.                                                                                  | -                                                         | `OIDC_CLIENT_ID`      | `oidc-client-id`      | `oidc.clientId`      |
| OIDC Signing Method   | Signing method used by the OIDC Issuer to sign tokens.                                                                            | `RS256`                                                   | `OIDC_SIGNING_METHOD` | `oidc-signing-method` | `oidc.signingMethod` |
| OIDC Scopes           | Scopes to required for authentication.                                                                                            | `openid`                                                  | `OIDC_SCOPES`         | `oidc-scopes`         | `oidc.scopes`        |
| Allowed Origins       | Comma separated list of origins to grant CORS access to. Useful if the MCP server will be accessed from the browser.              |                                                           | `ALLOWED_ORIGINS`     | `allowed-origins`     | `allowedOrigins`     |
| Log Level             | Controls the default level of logging the application will emit.                                                                  | `error`                                                   | `LOG_LEVEL`           | `log-level`           | `logging.level`      |
| Allowed Tools         | Comma separated list of tools to allow. If empty, all tools are allowed. Cannot be used in combination with "Disallowed Tools".   |                                                           | `ALLOWED_TOOLS`       | `allowed-tools`       | `tools.allowed`      |
| Disallowed Tools      | Comma separated list of tools to disallow. If empty, no tools are disallowed. Cannot be used in combination with "Allowed Tools". | `list_secrets,list_config_maps,get_secret,get_config_map` | `DISALLOWED_TOOLS`    | `disallowed-tools`    | `tools.disallowed`   |

> For more information on authentication configuration, see [Authentication and Authorisation](https://github.com/cturner8/kube-mcp/wiki/Authentication-and-Authorisation).

### Additional CLI Flags

The following configuration options are available through CLI flag only and as such, are not intended for normal usage:

- `out-of-cluster`: Boolean flag indicating that the MCP server is not running directly within a cluster and should instead rely on a kube config file.
- `kubeconfig`: Used in combination with the `out-of-cluster` flag to specify a kube config file path. Defaults to `~/.kube/config`.

## Chart Deployment Configuration

## Default Chart Configuration

See [charts/kube-mcp/values.yaml](https://github.com/cturner8/kube-mcp/blob/main/charts/kube-mcp/values.yaml) for the default `values.yaml` configuration.
