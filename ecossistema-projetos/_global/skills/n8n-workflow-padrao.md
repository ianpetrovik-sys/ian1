# Skill: n8n-workflow-padrao
**Status:** nova · **Projeto(s):** avatares-sexy-canvas, fandr-sites, anuncio-local, pacote-cadencia, sistema-operador

## Objetivo
Gerar qualquer automação n8n já com as 5 camadas obrigatórias (webhook → processamento → integração → tratamento de erro → log), exportável em JSON e testável por curl.

## Gatilhos
- "cria um fluxo no n8n", "automatiza X", "quando chegar Y faça Z".

## Instruções passo a passo
1. Arquitetura em 5 linhas: gatilho, transformação, destino, falha, log.
2. Nó **Webhook** (POST, `responseMode: lastNode`, path em kebab-case, header `X-Api-Key` validado num nó IF contra `$env.WEBHOOK_KEY`).
3. Nó **Code/Set** de processamento: normalizar payload (telefone com 55, trim, datas ISO).
4. Nó de **integração** (HTTP Request / Evolution API / Google Sheets / Gemini) com credenciais do cofre do n8n.
5. **Erro:** "Continue On Fail" nos nós externos + IF `{{$json.error}}` → ramo de alerta (WhatsApp do operador) + **Error Trigger workflow** global.
6. **Log:** append em Google Sheets/Supabase `logs` (timestamp, workflow, status, ms, payload_hash).
7. Exportar JSON → `automacoes/<nome>.json`.
8. Teste: `curl -X POST "$N8N_URL/webhook/<path>" -H "X-Api-Key: $WEBHOOK_KEY" -H "Content-Type: application/json" -d '{"teste":true}'`.

## Regras / restrições
- Credenciais só no cofre do n8n/`.env`. Nunca no JSON exportado.
- Idempotência: chave `id_evento` para não processar duas vezes.
- Timeouts explícitos (30 s HTTP), 3 retries com backoff.

## Formato de saída
JSON do workflow + curl de teste + checklist de teste + "erros prováveis" (CORS, webhook em modo teste vs produção, fuso horário, credencial expirada).
