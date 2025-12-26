To ensure secure access to the MCP server, integration with an OIDC authentication provider is required.

Authentication is always enforced, with the exception of the following HTTP routes:

- `/health`: Server health check route
- `/.well-known/oauth-protected-resource`: Serves Protected Resource Metadata (PRM) configuration to MCP clients.

## OIDC Issuer

Any OIDC compliant issuer can be used for authentication, the only requirement is that the issuer must expose an OpenID Configuration (typically available at `/.well-known/openid-configuration`).

Some example OIDC compliant issuers:

- Microsoft: `https://login.microsoftonline.com/common/v2.0`
- Google: `https://accounts.google.com`
- Okta: `https://{yourcompany}.okta.com`

Append `/.well-known/openid-configuration` to the issuer URL to view the OpenID Configuration, this will help determine the scopes and signing methods the provider supports.

## User Access Control

User based authentication is currently tied to a single OIDC client so user access control should be controlled by assigning the relevant users or groups of users to the OIDC client.

While you can optionally configure additional [custom scopes](#custom-scopes) to be required during authentication, this does not currently determine which tools are available so when configuring allowed and disallowed tools, these will be applied to all users.

## Custom Scopes

If supported by your OIDC issuer, you can optionally include additional custom scopes to better communicate to users the access they are granting when consenting in the authentication process. For example, you could register an `mcp` specific scope.

## Protected Resource Metadata

kube-mcp implements Protected Resource Metadata (PRM) discovery of the MCP specification to provide users with an interactive authentication that does not require any static API keys or tokens to be configured in advance.

This relies on the following:

- A PRM configuration available at `/.well-known/oauth-protected-resource`. This provides the required authentication metadata to MCP clients, allowing them to initiate an authentication flow. Example PRM configuration:
  ```json
  {
    "resource": "https://mcp.example.com",
    "authorization_servers": ["https://auth.example.com"],
    "scopes_supported": ["mcp"]
  }
  ```
- A `WWW-Authenticate` header returned in non-authenticated responses which points to the above PRM configuration. Example unauthorised response:
  ```
  HTTP/1.1 401 Unauthorized
  WWW-Authenticate: Bearer resource_metadata="https://mcp.example.com/.well-known/oauth-protected-resource",
                       scope="mcp"
  ```
- An MCP client that supports PRM discovery

For more information, see [Protected Resource Metadata Discovery Requirements](https://modelcontextprotocol.io/specification/2025-11-25/basic/authorization#protected-resource-metadata-discovery-requirements) from the MCP specification.
