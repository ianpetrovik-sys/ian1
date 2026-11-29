# Skill: fandr-whatsapp-agent
**Status:** nova (formaliza CODEX_HANDOFF_WHATSAPP_AGENT.md) · **Projeto:** p01-fandr

## Objetivo
Um único fluxo confiável de atendimento: mensagem → webhook → backend → LLM → resposta → log, 24/7 sem o PC ligado.

## Gatilhos (triggers)
- "o bot do WhatsApp", lead respondeu fora de hora

## Instruções passo a passo
1. Instância Evolution (skill global `evolution-api-whatsapp`)
2. n8n na VPS: Webhook → filtro opt-in/supressão → Groq (prompt Light Copy + base de conhecimento comercial) → resposta com presença "composing" → log Supabase
3. Estados do CRM: novo → qualificado → amostra enviada → proposta → aceite → pagamento
4. Handoff humano ao detectar preço/negociação/reclamação
5. Teste com 3 conversas roteirizadas

## Regras / restrições
- Nada de link de pagamento antes de aceite explícito
- Opt-out imediato e global
- Sem números inventados nas respostas

## Formato de saída
Workflow n8n exportado + 3 conversas de teste logadas + checklist (anti-ban, opt-out, fallback humano).
