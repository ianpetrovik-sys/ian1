# Skill: whatsapp-sexycanvas-seller
**Status:** existente (fonte `whatsapp-sexycanvas-seller`) · **Projeto:** p04-avatares-sexy-canvas

## Objetivo
Assistente vendedor humanizado no WhatsApp para cliente fechado.

## Gatilhos (triggers)
- Cliente fechou e quer atendimento automático

## Instruções passo a passo
1. Nicho/produto e pilares do Canvas
2. Instância Evolution (skill global)
3. System prompt anti-IA (template)
4. Cenário Make/n8n: Webhook → HTTP Ollama/Groq `/api/chat` → resposta → Evolution `sendText` com delay

## Regras / restrições
- Sem travessão, sem saudação robótica
- Balões curtos
- Handoff humano em fechamento

## Formato de saída
Cenário exportado + system prompt + 5 conversas de teste.
