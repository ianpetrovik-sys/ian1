# Skill: coleta-encartes
**Status:** nova · **Projeto:** i03-agente-ofertas-mercado

## Objetivo
Extrair preços estruturados de encartes.

## Gatilhos (triggers)
- Semanal

## Instruções passo a passo
1. Baixar encartes
2. OCR+LLM para JSON {produto, marca, unidade, preço, validade}
3. Normalizar nome
4. Validar amostra de 10%

## Regras / restrições
- Guardar fonte e data

## Formato de saída
Tabela de preços da semana.
