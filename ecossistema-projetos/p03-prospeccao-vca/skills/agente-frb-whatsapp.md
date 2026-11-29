# Skill: agente-frb-whatsapp
**Status:** existente (Agente FRB, gpt-4o-mini) · **Projeto:** p03-prospeccao-vca

## Objetivo
Atender e qualificar respostas dos leads VCA no WhatsApp.

## Gatilhos (triggers)
- Lead respondeu

## Instruções passo a passo
1. Webhook Evolution → n8n
2. Contexto do lead do Supabase
3. Resposta curta, humana, sem travessão
4. Handoff humano em preço/fechamento
5. Log

## Regras / restrições
- Opt-out imediato
- Sem promessas de resultado

## Formato de saída
Conversa logada + status atualizado.
