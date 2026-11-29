# Skill: crm-leads-planilha
**Status:** nova · **Projeto(s):** fandr-sites, avatares-sexy-canvas, anuncio-local, pacote-cadencia (B2B)

## Objetivo
Um único CRM leve em Google Sheets para todos os funis de prospecção, com status padronizado e próxima ação datada.

## Gatilhos
- Lead novo encontrado, demo publicada, mensagem enviada, resposta recebida. "atualiza o CRM", "quem eu preciso responder hoje?".

## Instruções passo a passo
1. Planilha `CRM-Operador`, aba `leads` com colunas: id · data · projeto · negócio · cidade · nicho · nota · nº avaliações · site · contato público · falha observável · prioridade (A/B/C) · status · link demo/amostra · última ação · próxima ação · data próxima · valor potencial · opt-out.
2. Status único: `encontrado → em análise → demo pronta → publicado → contatado → respondeu → proposta → ganho | perdido | descartado`.
3. Toda linha tem "próxima ação" + data. Sem data = lead morto.
4. Relatório diário: leads com data próxima ≤ hoje.

## Regras / restrições
- Só dado público e profissional (LGPD: legítimo interesse, opt-out honrado e registrado).
- Nunca reabordar quem pediu opt-out.

## Formato de saída
Linha atualizada + lista "fazer hoje" com até 5 itens.
