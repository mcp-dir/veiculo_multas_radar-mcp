---
name: veiculo_multas_radar-mcp
description: Skill da REST API do Multas de Trânsito (Radar Federal) na MCP.AI: 1 endpoint em /api/veiculo_multas_radar. Consulta as multas de um veículo na plataforma federal que unifica os órgãos autuadores, a partir da placa e do RENAVAM, com valor, situação, local, pontos e órgão autuador. Hospedado pela plataforma, sem credenciais, pague por consulta com crédito pré-pago. Autentique com workspace API key (sk_live) gerada em app.mcp.ai/settings/api-keys. Use quando o usuário pedir algo coberto pelos endpoints.
---

# Multas de Trânsito (Radar Federal) — REST API skill

Você tem acesso à **Multas de Trânsito (Radar Federal)** REST API na MCP.AI.

> Consulta as multas de um veículo na plataforma federal que unifica os órgãos autuadores, a partir da placa e do RENAVAM, com valor, situação, local, pontos e órgão autuador. Hospedado pela plataforma, sem credenciais, pague por consulta com crédito pré-pago.

## Base URL

```
https://api.mcp.ai/api/veiculo_multas_radar
```

Todo endpoint é um **POST** na Base URL + o path abaixo. Os parâmetros vão no corpo JSON.

## Autenticação

Inclua em toda request:

```
Authorization: Bearer sk_live_...
Content-Type: application/json
```

> Gere sua chave em **https://app.mcp.ai/settings/api-keys** (workspace API key `sk_live_…`, não expira, revogável). Uma única chave serve pra todos os seus MCPs.

## Formato de resposta

```json
{ "ok": true, "tool": "<tool_id>", "result": <payload> }
```

## Exemplo cURL

```bash
curl -X POST https://api.mcp.ai/api/veiculo_multas_radar/consultar \
  -H "Authorization: Bearer sk_live_..." \
  -H "Content-Type: application/json" \
  -d '{"Placa":"...","Renavam":"..."}'
```

## Reportar problemas

Se um endpoint retornar erro, vazio ou dado inesperado, reporte (não desista calado): **POST /api/veiculo_multas_radar/report** com `{ "message": "...", "context"?: "...", "conversation"?: [...] }`. Isso notifica o time da MCP.AI.

## Endpoints (1)

#### `veiculo_multas_radar_consultar`

Consulta as multas de um veículo na plataforma federal que unifica os órgãos autuadores, a partir da placa e do RENAVAM, com valor, situação, local, pontos e órgão autuador. _(POST /api/veiculo_multas_radar/consultar)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `Placa` | string | Sim | Parâmetro de consulta "Placa". |
| `Renavam` | string | Sim | Parâmetro de consulta "Renavam". |
| `completo` | boolean | Não | Opcional. Por padrão (false) listas longas vêm resumidas aos primeiros itens, com a contagem total preservada. Use true para a resposta COMPLETA na mesma consulta. |

---

Este MCP também funciona via **conexão MCP** (Claude / Cursor) em `https://api.mcp.ai/p_veiculo_multas_radar` — veja o [README](../../README.md). A skill acima é pra consumir a **REST API** direto (agente próprio / código).
