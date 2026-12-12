# Installing the Identik MCP servers (instructions for AI agents such as Cline)

Identik's MCP servers are **remote** (hosted by Identik). There is nothing to clone, build or run locally.

## 1. Pick the endpoint

| Platform | Production | Sandbox (evaluation, documents not valid) |
|---|---|---|
| Firma Electrónica (Art. 5, Ley 25.506) | `https://electronica.identik.me/api/mcp` | `https://sandbox-electronica.identik.me/api/mcp` |
| Firma Digital (Art. 2, Ley 25.506) | `https://firma.identik.me/api/mcp` | `https://sandbox-firma.identik.me/api/mcp` |

Install one or both. If the user does not say which, ask; for a test or evaluation use a sandbox endpoint.

## 2. Token

Every endpoint needs an Identik API token in the header `Authorization: Bearer api_...`. The user generates it in their Identik account under **Configuración → API Tokens**, or requests one at contacto@identik.me. Each platform (and each sandbox) has its own token. If the user has not given you a token, write the placeholder `api_REPLACE_ME` and tell them to replace it. Never ask the user for a signer's PIN or OTP.

## 3. Cline configuration

Add the server to Cline's MCP settings file, `cline_mcp_settings.json` (the VS Code extension's MCP settings file, or `~/.cline/data/settings/cline_mcp_settings.json` for Cline CLI). Keep any servers already in the file.

```json
{
  "mcpServers": {
    "identik-electronica": {
      "type": "streamableHttp",
      "url": "https://electronica.identik.me/api/mcp",
      "headers": {
        "Authorization": "Bearer api_REPLACE_ME"
      }
    }
  }
}
```

`"type": "streamableHttp"` is required. Without it Cline uses SSE, the server answers HTTP 405 and no tools load.

Cline CLI equivalent:

```bash
cline mcp install identik-electronica --transport streamableHttp \
  --header "Authorization: Bearer api_REPLACE_ME" \
  https://electronica.identik.me/api/mcp --yes
```

## 4. Verify

With a valid token the server connects and lists 11 tools: `listar_plantillas`, `listar_documentos`, `obtener_documento`, `crear_documento_desde_plantilla`, `enviar_documento`, `reenviar_invitacion`, `descargar_documento_firmado`, `descargar_constancia`, `traza_auditoria`, `validar_pdf`, `estado_cuenta`. `estado_cuenta` returns the account's credits and `listar_plantillas` its templates.

While the placeholder `api_REPLACE_ME` is in place the server answers `401` ("Token de API inválido.") to every request, including `initialize`, so Cline shows the server as not connected until the user pastes a real token. That is expected. To check the endpoint itself before the token arrives, `initialize` and `tools/list` work **without** an `Authorization` header:

```bash
curl -s https://electronica.identik.me/api/mcp -X POST \
  -H 'content-type: application/json' -H 'accept: application/json, text/event-stream' \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list"}'
```

More detail: [README.md](README.md).
