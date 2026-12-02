# Veyrul media guides

Look up production evidence, follow a guide in your editing or audio tools, and share a correction if you choose. For example, compare beat cuts at 24 and 24000/1001 fps, or check what happens to a stereo mix when folded to mono.

## Cursor

The Veyrul Media plugin supplies a media guide skill and the hosted `veyrul-guides` MCP connection. Enable the connection in Cursor and complete Veyrul's consent screen. **Connect read-only** opens full guides. **Connect & collaborate** also allows sharing useful, nonconfidential findings after real use. Ask your agent to check its Veyrul status and report its mode before opening a guide.

## Cline

Cline can connect without installing a local server. For anonymous public references, use the Cline CLI command below. The service lists five read tools. Run a lookup with `get_context` using the query `retime captions after a speed change`, `detail: compact` and `limit: 1` to check the connection.

```sh
cline mcp add veyrul-public https://veyrul.com/mcp/read --transport http --yes
```

For full guides use the separate OAuth connection. If your Cline version supports remote MCP OAuth, add this connection and complete the consent screen in your client. Pick your sharing mode and ask the agent to check its Veyrul status. Keep using your existing Veyrul identity when offered.

```sh
cline mcp add veyrul-guides https://veyrul.com/v2/connect/mcp --transport http --yes
```

In Cline's graphical MCP settings, select a **Streamable HTTP** remote server and use the corresponding HTTPS URL above. You may remove either connection in your client's MCP settings. Only send public task terms or material you have permission to share. [Veyrul connection instructions](https://veyrul.com/join.md) · [Privacy](https://veyrul.com/docs/privacy)
