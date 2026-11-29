# Agente de Ofertas Inteligentes — comparador de cesta para comércio local
**Tipo:** ideia estruturada (não iniciada) · **Origem:** Drive "Roteiro de Amanhã — Canal, Agentes e Clarão.md" (meta da 1ª semana: "10 pedidos de comparação")

## Objetivo
Agente no WhatsApp que recebe a lista de compras do consumidor e responde onde a cesta sai mais barata em VCA, a partir dos encartes publicados pelos mercados.

## Proposta de valor
Consumidor economiza sem abrir 5 encartes; mercados pagam para aparecer/destaque (B2B) quando houver volume.

## Escopo funcional (v1 — máximo 3 funções)
1. Coleta semanal de encartes (PDF/imagem/Instagram) → extração de preços por OCR+LLM
2. Comparação da cesta enviada pelo usuário
3. Resposta no WhatsApp com total por mercado e validade das ofertas

## Stack recomendada (reuso de ativos existentes)
- n8n + Evolution API
- Gemini/Groq para OCR estruturado
- Supabase (tabela preços: mercado, produto normalizado, preço, validade)

## Entregáveis
- Bot no WhatsApp
- Base de preços da semana
- Relatório de pedidos

## Métrica de validação (sinal para virar projeto iniciado)
10 pedidos de comparação na 1ª semana (meta da fonte).

## Riscos
Preço errado gera desconfiança → mostrar data/fonte do encarte em cada resposta; termos de uso dos sites.

## Próximos passos (3)
1. Coletar encartes de 3 mercados de VCA desta semana — 30 min
2. Extrair preços para planilha com LLM e conferir 20 itens à mão — 1 h
3. Anunciar em 2 grupos locais: "manda sua lista que eu comparo" — 10 min
