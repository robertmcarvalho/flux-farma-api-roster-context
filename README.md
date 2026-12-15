# Flux Farma — API Roster Context

**Contrato:** v1.1  
**Produto:** Flux Farma  
**Público:** engenheiros de integração  
**Idioma:** Português (Brasil)

Especificação OpenAPI 3: [`openapi/openapi.yaml`](./openapi/openapi.yaml) (versão **1.1.0**).  
Exemplos de chamada: [`examples/curl.md`](./examples/curl.md).

---

## 1. Introdução

A API **Roster Context** expõe, de forma machine-to-machine (M2M), o contexto operacional de uma farmácia: dados básicos da unidade, analista responsável (atendente primário), líder e entregadores ativos vinculados, incluindo o **template semanal de horário** (`work_schedule`) de cada entregador.

Use este endpoint quando **sua integração** precisar consultar quem atende a farmácia e quais são os horários de trabalho dos entregadores — **sem** escrever dados e **sem** depender de painéis humanos.

**Escopo do contrato v1.1**

| Incluído | Fora do escopo (MVP) |
|----------|----------------------|
| Farmácia, analista primário, líder, entregadores ativos | Atendente secundário / por setor |
| Consulta por UUID **ou** CNPJ | Escrita / mutação de vínculos |
| `work_schedule` semanal (template canônico) | Escala dia a dia (roster diário) |
| Leitura (`GET`) autenticada por token | Operações de escrita |

---

## 2. Pré-requisitos

Antes de integrar, você precisa de:

1. **Token de API** fornecido pela Flux (`sk_…`), com o escopo `pharmacies:roster-context:read`.
2. **HTTPS** — todas as chamadas devem usar TLS; HTTP não é suportado em produção.
3. **Identificador da farmácia** no workspace do token: **UUID** (`pharmacy id`) **ou** **CNPJ** (14 dígitos, com ou sem máscara).
4. Cliente HTTP capaz de enviar o header `Authorization: Bearer …` e interpretar JSON.

O workspace (tenant) é **sempre** o associado ao token. Não envie headers de workspace; eles são ignorados para fins de autorização.

---

## 3. Ambiente

| Ambiente | URL base | Observação |
|----------|----------|------------|
| **Produção** | `https://flux-farma-api-jwdt7fuzma-uc.a.run.app` | Ambiente oficial para integração. URL regional equivalente pode existir em `*.us-central1.run.app`. |
| Homologação | Sob demanda / local | HML não é URL pública padrão. Quando necessário, a Flux indica host e credenciais **separados** (não reutilize tokens de produção). |

**Paths completos (produção):**

```text
https://flux-farma-api-jwdt7fuzma-uc.a.run.app/api/external/pharmacies/{id}/roster-context
https://flux-farma-api-jwdt7fuzma-uc.a.run.app/api/external/pharmacies/by-cnpj/{cnpj}/roster-context
```

---

## 4. Autenticação

| Item | Valor |
|------|--------|
| Esquema | `Authorization: Bearer <token>` |
| Formato do token | Prefixo `sk_` (ex.: `sk_exemplo_nao_usar_em_producao`) |
| Escopo obrigatório | `pharmacies:roster-context:read` |

### Exemplo de header

```http
Authorization: Bearer sk_exemplo_nao_usar_em_producao
```

### Segurança

- Guarde o token em cofre de segredos (Vault, Secret Manager, variáveis de ambiente protegidas).
- **Não** versionar o token em Git, tickets, logs de aplicação ou capturas de tela.
- Em caso de vazamento ou suspeita, solicite **rotação imediata** à Flux e descarte o valor antigo.
- O segredo é mostrado **uma única vez** na criação; a Flux armazena apenas o hash.

Tokens sem o escopo exigido recebem **403**. Token ausente, malformado ou desconhecido → **401**.

---

## 5. Endpoints

Ambos os endpoints usam o mesmo escopo, a mesma autenticação e o **mesmo formato de resposta**.

### 5.1 Por UUID

| Item | Valor |
|------|--------|
| Método | `GET` |
| Path | `/api/external/pharmacies/{id}/roster-context` |
| Content-Type da resposta | `application/json` |

#### Path parameters

| Nome | Tipo | Obrigatório | Descrição |
|------|------|-------------|-----------|
| `id` | UUID (string) | Sim | Identificador da farmácia no workspace do token |

### 5.2 Por CNPJ

| Item | Valor |
|------|--------|
| Método | `GET` |
| Path | `/api/external/pharmacies/by-cnpj/{cnpj}/roster-context` |
| Content-Type da resposta | `application/json` |

#### Path parameters

| Nome | Tipo | Obrigatório | Descrição |
|------|------|-------------|-----------|
| `cnpj` | string | Sim | CNPJ da farmácia (14 dígitos). Aceita máscara (`74.457.847/0001-36`); a API normaliza removendo pontuação. |

#### Regras de CNPJ

- Após normalização, o valor deve ter **exatamente 14 dígitos**; caso contrário → **400**.
- Prefira enviar **somente dígitos** no path. Se usar máscara com `/`, faça URL-encode (`%2F`); caso contrário o path quebra.
- A busca é restrita ao `workspace_id` do token (mesmo isolamento do UUID).
- Se houver mais de um cadastro com o mesmo CNPJ, a API prefere status `active`; se ainda houver ambiguidade → **409**.

### Query / body

Não há query parameters nem body neste contrato.

---

## 6. Request de exemplo

Substitua `{PHARMACY_UUID}`, `{CNPJ}` e o token de exemplo pelos valores reais fornecidos pela Flux.  
Exemplos prontos também em [`examples/curl.md`](./examples/curl.md).

### cURL — por UUID

```bash
curl -sS \
  "https://flux-farma-api-jwdt7fuzma-uc.a.run.app/api/external/pharmacies/{PHARMACY_UUID}/roster-context" \
  -H "Authorization: Bearer sk_exemplo_nao_usar_em_producao" \
  -H "Accept: application/json"
```

### cURL — por CNPJ

```bash
curl -sS \
  "https://flux-farma-api-jwdt7fuzma-uc.a.run.app/api/external/pharmacies/by-cnpj/{CNPJ}/roster-context" \
  -H "Authorization: Bearer sk_exemplo_nao_usar_em_producao" \
  -H "Accept: application/json"
```

### PowerShell — por UUID

```powershell
$base = "https://flux-farma-api-jwdt7fuzma-uc.a.run.app"
$id   = "{PHARMACY_UUID}"
$token = "sk_exemplo_nao_usar_em_producao"

Invoke-RestMethod `
  -Method GET `
  -Uri "$base/api/external/pharmacies/$id/roster-context" `
  -Headers @{
    Authorization = "Bearer $token"
    Accept        = "application/json"
  }
```

### PowerShell — por CNPJ

```powershell
$base = "https://flux-farma-api-jwdt7fuzma-uc.a.run.app"
$cnpj = "{CNPJ}"
$token = "sk_exemplo_nao_usar_em_producao"

Invoke-RestMethod `
  -Method GET `
  -Uri "$base/api/external/pharmacies/by-cnpj/$cnpj/roster-context" `
  -Headers @{
    Authorization = "Bearer $token"
    Accept        = "application/json"
  }
```

---

## 7. Response 200 — campos

Resposta bem-sucedida: HTTP **200** com o objeto abaixo.

### Exemplo JSON

```json
{
  "pharmacy": {
    "id": "11111111-1111-1111-1111-111111111111",
    "trade_name": "Farmácia Exemplo",
    "status": "active",
    "city": "Belo Horizonte",
    "state": "MG"
  },
  "analyst": {
    "id": "22222222-2222-2222-2222-222222222222",
    "name": "Ana Silva",
    "email": "ana@example.local"
  },
  "leader": {
    "id": "33333333-3333-3333-3333-333333333333",
    "name": "Carlos Líder",
    "phone": "5531999990001"
  },
  "drivers": [
    {
      "id": "44444444-4444-4444-4444-444444444444",
      "name": "João Entregador",
      "phone": "5531999990002",
      "status": "active",
      "is_primary": true,
      "is_active_link": true,
      "work_schedule": {
        "timezone": "America/Sao_Paulo",
        "weekly": {
          "monday": { "is_open": true, "intervals": [{ "start": "08:00", "end": "18:00" }] },
          "tuesday": { "is_open": true, "intervals": [{ "start": "08:00", "end": "18:00" }] },
          "wednesday": { "is_open": true, "intervals": [{ "start": "08:00", "end": "18:00" }] },
          "thursday": { "is_open": true, "intervals": [{ "start": "08:00", "end": "18:00" }] },
          "friday": { "is_open": true, "intervals": [{ "start": "08:00", "end": "18:00" }] },
          "saturday": { "is_open": false, "intervals": [] },
          "sunday": { "is_open": false, "intervals": [] }
        },
        "holidays": []
      }
    }
  ]
}
```

### Objeto raiz

| Campo | Tipo | Nullable | Descrição |
|-------|------|----------|-----------|
| `pharmacy` | object | Não | Dados da farmácia consultada |
| `analyst` | object \| null | Sim | Atendente primário (`primary_attendant`); `null` se não houver |
| `leader` | object \| null | Sim | Líder da farmácia; `null` se não houver |
| `drivers` | array | Não | Entregadores ativos vinculados (pode ser `[]`) |

### `pharmacy`

| Campo | Tipo | Nullable | Descrição |
|-------|------|----------|-----------|
| `id` | string (UUID) | Não | ID da farmácia |
| `trade_name` | string | Não | Nome fantasia |
| `status` | string | Não | Status cadastral (ex.: `active`) |
| `city` | string \| null | Sim | Cidade |
| `state` | string \| null | Sim | UF |

### `analyst` (quando não for `null`)

| Campo | Tipo | Nullable | Descrição |
|-------|------|----------|-----------|
| `id` | string (UUID) | Não | ID do usuário analista |
| `name` | string | Não | Nome |
| `email` | string \| null | Sim | E-mail |

### `leader` (quando não for `null`)

| Campo | Tipo | Nullable | Descrição |
|-------|------|----------|-----------|
| `id` | string (UUID) | Não | ID do líder |
| `name` | string | Não | Nome |
| `phone` | string \| null | Sim | Telefone (formato armazenado pela Flux) |

**Regra de resolução do líder:** preferência pelo líder direto da farmácia; se ausente, usa o primeiro vínculo ativo em links de líder↔farmácia.

### Itens de `drivers[]`

Apenas entregadores com vínculo ativo na farmácia **e** `status = active`. Ordenação: primários primeiro, depois nome (`pt-BR`).

| Campo | Tipo | Nullable | Descrição |
|-------|------|----------|-----------|
| `id` | string (UUID) | Não | ID do entregador |
| `name` | string | Não | Nome |
| `phone` | string \| null | Sim | Telefone |
| `status` | string | Não | Status do entregador (neste contrato: `active`) |
| `is_primary` | boolean | Não | Indica se é o vínculo primário com a farmácia |
| `is_active_link` | boolean | Não | Vínculo ativo (sempre `true` neste endpoint) |
| `work_schedule` | object \| null | Sim | Template semanal de horário; ver seção 8 |

---

## 8. Formato de `work_schedule`

`work_schedule` é o **template semanal canônico** de horário comercial/trabalho — **não** é uma escala diária nem um calendário de plantões.

Quando ausente ou vazio na origem, o campo vem como `null`.

### Estrutura

| Campo | Tipo | Descrição |
|-------|------|-----------|
| `timezone` | string | Fuso IANA (ex.: `America/Sao_Paulo`) |
| `weekly` | object | Um objeto por dia da semana (chaves em inglês) |
| `holidays` | array | Exceções por data (pode ser `[]`) |

### Dias em `weekly`

Chaves fixas: `monday`, `tuesday`, `wednesday`, `thursday`, `friday`, `saturday`, `sunday`.

Cada dia:

| Campo | Tipo | Descrição |
|-------|------|-----------|
| `is_open` | boolean | `true` se há expediente naquele dia da semana |
| `intervals` | array | Faixas horárias; vazio quando fechado |

Cada intervalo:

| Campo | Tipo | Formato | Descrição |
|-------|------|---------|-----------|
| `start` | string | `HH:mm` | Início (hora local do `timezone`) |
| `end` | string | `HH:mm` | Fim (hora local do `timezone`) |

### Itens de `holidays[]`

| Campo | Tipo | Obrigatório | Descrição |
|-------|------|-------------|-----------|
| `date` | string | Sim | Data `YYYY-MM-DD` |
| `is_open` | boolean | Sim | Se opera naquela data |
| `intervals` | array | Não | Intervalos `HH:mm` quando aberto |
| `name` | string | Não | Rótulo opcional do feriado/exceção |

### Interpretação recomendada

- Avalie o dia/hora no fuso indicado em `timezone`.
- Use `weekly` como regra recorrente; aplique `holidays` como override por data quando presentes.
- Não assuma que intervalos cobrem 24h ou que há no máximo um intervalo por dia — o array pode ter zero, um ou vários intervalos.

---

## 9. Códigos de erro

Corpo típico: JSON com campo `error` (string). Em **403** por escopo, pode haver também `scope`.

| HTTP | Quando | Exemplo de corpo |
|------|--------|------------------|
| `400` | `id` não é UUID válido **ou** CNPJ inválido (≠ 14 dígitos após normalizar) | `{ "error": "id de farmácia inválido" }` / `{ "error": "CNPJ inválido" }` |
| `401` | Bearer ausente, inválido ou token desconhecido | `{ "error": "Não autorizado" }` |
| `403` | Token sem escopo `pharmacies:roster-context:read` | `{ "error": "Acesso negado", "scope": "pharmacies:roster-context:read" }` |
| `404` | Farmácia inexistente **ou** de outro workspace (mesma mensagem) | `{ "error": "Farmácia não encontrada" }` |
| `409` | Mais de uma farmácia ativa (ou ambígua) com o mesmo CNPJ no workspace | `{ "error": "Mais de uma farmácia encontrada para este CNPJ no workspace" }` |
| `5xx` | Erro interno / indisponibilidade | `{ "error": "…" }` |

**Observações**

- O **404** não distingue “não existe” de “outro tenant”, de propósito (isolamento de tenancy).
- Estes endpoints **não** aplicam rate limit de aplicação dedicado; em camadas de infraestrutura pode haver limitação genérica — trate `429`/`503` com backoff se ocorrerem.

---

## 10. Boas práticas

1. **Cache** — a leitura é relativamente estável; cacheie por alguns minutos na sua integração (ex.: 1–5 min) e invalide sob demanda se o processo exigir dados mais frescos.
2. **Volume** — evite polling agressivo por farmácia; prefira cache + refresh sob evento ou janela agendada.
3. **Idempotência** — `GET` é seguro e idempotente; retries sem side effect são adequados (com jitter em falhas 5xx).
4. **PII** — nome, e-mail e telefone são dados pessoais; retenha só o necessário ao fluxo, com controle de acesso e política de retenção no seu lado.
5. **Segredos** — nunca logar o Bearer completo; mascare tokens em telemetria.
6. **Contrato** — não dependa de campos não documentados; trate `analyst` / `leader` / `work_schedule` como nullable.

---

## 11. FAQ

**O token funciona em mais de um workspace?**  
Não. Cada token está vinculado a um único `workspace_id`.

**Por que recebi 404 com um UUID que “existe”?**  
Provavelmente a farmácia não pertence ao workspace do token, ou o ID está incorreto. A API responde com a mesma mensagem em ambos os casos.

**`analyst` ou `leader` podem vir `null`?**  
Sim. Integre tratando ausência como estado válido.

**`work_schedule` é a escala do dia?**  
Não. É o template semanal (e feriados/exceções). Escala diária detalhada está fora do v1.1.

**Posso criar ou alterar vínculos por esta API?**  
Não. O contrato v1.1 é somente leitura.

**Posso consultar por CNPJ em vez de UUID?**  
Sim. Use `GET /api/external/pharmacies/by-cnpj/{cnpj}/roster-context` (mesmo auth e mesmo payload).

**Preciso enviar `X-Workspace-Id`?**  
Não. A tenancy vem exclusivamente do token.

---

## 12. Changelog do contrato

| Versão | Data | Descrição |
|--------|------|-----------|
| **v1.1** | 2026-12-15 | Adiciona `GET …/by-cnpj/{cnpj}/roster-context` (mesmo auth, mesmo payload). CNPJ normalizado para 14 dígitos; `400` inválido; `409` ambíguo. |
| **v1.0** | 2026-12-15 | Contrato inicial: `GET …/roster-context`, escopo `pharmacies:roster-context:read`, payload `pharmacy` + `analyst` + `leader` + `drivers[]` com `work_schedule` semanal. |

Alterações breaking futuras serão versionadas (novo path ou nova major neste kit). Campos adicionais **não breaking** podem aparecer; ignore chaves desconhecidas com segurança.
