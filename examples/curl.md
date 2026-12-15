# Exemplos de chamada — Roster Context

Substitua `{PHARMACY_UUID}`, `{CNPJ}` e o token de exemplo pelos valores reais fornecidos pela Flux.

**Não** versionar tokens reais neste repositório.

Base de produção:

```text
https://flux-farma-api-jwdt7fuzma-uc.a.run.app
```

---

## cURL — por UUID

```bash
curl -sS \
  "https://flux-farma-api-jwdt7fuzma-uc.a.run.app/api/external/pharmacies/{PHARMACY_UUID}/roster-context" \
  -H "Authorization: Bearer sk_exemplo_nao_usar_em_producao" \
  -H "Accept: application/json"
```

## cURL — por CNPJ (somente dígitos)

```bash
curl -sS \
  "https://flux-farma-api-jwdt7fuzma-uc.a.run.app/api/external/pharmacies/by-cnpj/74457847000136/roster-context" \
  -H "Authorization: Bearer sk_exemplo_nao_usar_em_producao" \
  -H "Accept: application/json"
```

## cURL — por CNPJ com máscara (URL-encoded)

```bash
curl -sS \
  "https://flux-farma-api-jwdt7fuzma-uc.a.run.app/api/external/pharmacies/by-cnpj/74.457.847%2F0001-36/roster-context" \
  -H "Authorization: Bearer sk_exemplo_nao_usar_em_producao" \
  -H "Accept: application/json"
```

---

## PowerShell — por UUID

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

## PowerShell — por CNPJ

```powershell
$base = "https://flux-farma-api-jwdt7fuzma-uc.a.run.app"
$cnpj = "74457847000136"
$token = "sk_exemplo_nao_usar_em_producao"

Invoke-RestMethod `
  -Method GET `
  -Uri "$base/api/external/pharmacies/by-cnpj/$cnpj/roster-context" `
  -Headers @{
    Authorization = "Bearer $token"
    Accept        = "application/json"
  }
```
