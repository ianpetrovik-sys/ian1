# Skill: inventario-n8n
**Status:** nova · **Projeto:** i01-fabrica-de-agentes

## Objetivo
Listar e classificar todos os workflows da instância n8n.

## Gatilhos (triggers)
- "o que tem no n8n?", início da Fábrica

## Instruções passo a passo
1. GET `/api/v1/workflows` com `X-N8N-API-KEY` (do .env)
2. Para cada: nome, ativo, última execução, taxa de erro (GET /executions)
3. Classificar ativo/quebrado/órfão
4. Exportar JSONs para Git (sem credenciais)

## Regras / restrições
- Somente leitura nesta etapa

## Formato de saída
Tabela + pasta `automacoes/`.
