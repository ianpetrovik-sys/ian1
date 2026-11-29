# Fábrica de Agentes — biblioteca de automações reutilizáveis
**Tipo:** ideia estruturada (não iniciada) · **Origem:** Notion (Pendente: "Reduzir trabalho repetitivo"; próxima ação "Verificar estado do n8n e fluxos já existentes"; página em branco)

## Objetivo
Transformar os fluxos espalhados (8 workflows VCA, pipeline Clarão, agente FANDR, Zaia) em módulos n8n padronizados, documentados e clonáveis por cliente em < 30 min.

## Proposta de valor
Cada automação nova custa 1 vez; cada cliente novo custa só configuração. Base técnica para vender "agente pronto" (i05) e para o "funciona enquanto eu durmo" (IAN).

## Escopo funcional (v1 — máximo 3 funções)
1. Inventário: lista de todos os workflows da VPS com estado (ativo/quebrado/órfão)
2. Biblioteca: 6 módulos-base (entrada WhatsApp, qualificação LLM, CRM, agendamento, alerta de erro, log)
3. Clonagem: script que importa um módulo com variáveis do cliente

## Stack recomendada (reuso de ativos existentes)
- n8n na VPS Hostinger (srv1602607.hstgr.cloud)
- Supabase (logs e CRM)
- Evolution API
- Groq/gpt-4o-mini
- Git para versionar JSONs

## Entregáveis
- `automacoes/` com JSONs versionados
- README por módulo (entrada, saída, variáveis, teste curl)
- Planilha de inventário

## Métrica de validação (sinal para virar projeto iniciado)
Um módulo reutilizado em 2 projetos diferentes sem editar código.

## Próximos passos (3)
1. Rodar `inventario-n8n` na VPS — 30 min
2. Extrair o módulo "entrada WhatsApp + log" do workflow mais estável — 1 h
3. Clonar para um cliente-teste — 30 min
