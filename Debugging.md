## Start the inspector

Start the MCP inspector using npm:

```sh
npx @modelcontextprotocol/inspector --transport http --server-url http://localhost:9000/mcp
# (Optional) Disable auto-open in browser when starting the inspector
MCP_AUTO_OPEN_ENABLED=false npx @modelcontextprotocol/inspector --transport http --server-url http://localhost:9000/mcp
```

Once the inspector opens, ensure the "HTTP" transport is selected and Connection Type is "Via Proxy".
