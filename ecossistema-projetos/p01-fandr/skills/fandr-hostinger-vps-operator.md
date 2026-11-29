# Skill: fandr-hostinger-vps-operator
**Status:** existente (Drive AGENT_HOSTINGER_VPS.md) · **Projeto:** p01-fandr

## Objetivo
Operar VPS, domínios e DNS da Hostinger para clientes e para o n8n.

## Gatilhos (triggers)
- "aponta o domínio", "sobe o n8n", "SSL", "DNS"

## Instruções passo a passo
1. Ler estado atual (VPS, domínios, DNS) antes de mudar
2. Propor mudança e pedir confirmação
3. Aplicar, validar HTTPS e registrar em `ops-log.md`

## Regras / restrições
- Nunca alterar DNS de cliente sem autorização
- Credenciais só via `.env`/cofre

## Formato de saída
Mudança aplicada + teste (curl -I) + linha no log.
