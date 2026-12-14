# Multas de Trânsito (Radar Federal)

### Multas de Trânsito (Radar Federal) for Claude, ChatGPT and AI agents

Looks up a vehicle's fines on the federal platform that unifies the issuing agencies, from the plate and RENAVAM, with amount, status, place, points, and issuing agency. Platform-hosted, no credentials, pay per query with prepaid credit.

- 📊 **1 tool**
- 🔒 **Read-only**
- 💬 **Works with any MCP client**: Claude Desktop, Cursor, VS Code, Cline, Continue
- 🔑 **Magic-link login (no password)**

[Versão em português](README.md) · [Full docs (PT-BR)](docs/) · [Agent skill](skills/)

---

## One-click install

### Claude (Web and Desktop)

Anthropic unified MCP installation at `claude.ai/customize/connectors`. **The same link works for Claude Web and Claude Desktop** (just be logged in):

[➕ Open in Claude and connect](https://claude.ai/new?modal=add-custom-connector#settings/customize-connectors)

**Manual** (if the deeplink does not open): [claude.ai/customize/connectors](https://claude.ai/customize/connectors?surface=cowork) → **+** → **Add custom connector** → paste **Name** `Multas de Trânsito (Radar Federal)` and **URL** `https://api.mcp.ai/p_veiculo_multas_radar`.

### Cursor

[➕ Install Multas de Trânsito (Radar Federal) in Cursor](cursor://anysphere.cursor-deeplink/mcp/install?name=veiculo_multas_radar&config=eyJ1cmwiOiJodHRwczovL2FwaS5tY3AuYWkvcF92ZWljdWxvX211bHRhc19yYWRhciJ9)

### VS Code (Copilot Chat)

[➕ Install Multas de Trânsito (Radar Federal) in VS Code](vscode:mcp/install?name=veiculo_multas_radar&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fapi.mcp.ai%2Fp_veiculo_multas_radar%22%7D)

### ChatGPT, Manus, OpenClaw and 40+ other clients

Works with any MCP client that speaks **MCP over HTTP**. The server URL is always:

```
https://api.mcp.ai/p_veiculo_multas_radar
```

Per-client details: [INSTALL.md](INSTALL.md).

---

## Example prompts

```
Which fines does plate ABC1D23, RENAVAM 12345678901, have?
Open fines for vehicle ABC1D23
```

---

## 1 tool available

| Tool | Description |
|---|---|
| `veiculo_multas_radar_consultar` | Consulta as multas de um veículo na plataforma federal que unifica os órgãos autuadores, a partir da placa e do RENAVAM, com valor, situação, local, pontos e órgão autuador. |

Details for each tool: [docs/ferramentas.md](docs/ferramentas.md) (PT-BR)

---

## Pricing

Prepaid credit wallet, pay per use. See [docs/precos.md](docs/precos.md) (PT-BR).

---

## Privacy & data protection

- **Read-only**, no tool changes data at the source.
- **Sub-processors**: the LLM host you choose (Claude, ChatGPT, Cursor, your own agent). Full list in [docs/privacidade-lgpd.md](docs/privacidade-lgpd.md).
- Data returned by the tools is sent to **the LLM host you choose**, a sub-processor outside our control. We recommend plans with training opt-out.

---

## FAQ

**Is the server open source?**
The server is proprietary (hosted). This repository is the public wrapper with manifests, docs and skills, all MIT.

**Can I use it with my own agent (not Claude/Cursor)?**
Yes, any client that speaks MCP over HTTP. URL: `https://api.mcp.ai/p_veiculo_multas_radar`.


---

## Support

- 📧 [veiculo_multas_radar@mcp.ai](mailto:veiculo_multas_radar@mcp.ai)
- 🐛 [GitHub Issues](https://github.com/mcp-dir/veiculo_multas_radar-mcp/issues)
- 📄 [docs/](docs/)

---

## License

MIT — see [LICENSE](LICENSE). The MCP server at `api.mcp.ai/p_veiculo_multas_radar` is proprietary (hosted); this repo (manifests, docs, skills) is MIT.
