# squad-fandr-mvp
**Status:** completado (Relatório MVP listava 8 frentes sem personas, handoffs nem skills) · **Projeto:** p01-fandr

## Objetivo
Operar a FANDR de ponta a ponta: prospectar, produzir com acabamento humano, vender e entregar dentro das regras de conformidade.

## Agentes
| Agente | Persona | Especialidade | Skill |
|---|---|---|---|
| Maestro FANDR | Diretor de operações otimista | Orquestração, prioridade, prazo | `revisao-semanal-inventario` |
| Estrategista/Pesquisa | Analista de mercado local | Nicho, concorrência, dado público | `pesquisa-publica-cliente` |
| Prospector | Caçador de Maps | Leads qualificados | squad global `squad-prospeccao-local` |
| Conformidade de Contato | Guardião LGPD | Opt-in, supressão, limites de envio | `evolution-api-whatsapp`, `crm-leads-planilha` |
| Direitos e Ativos | Curador de licenças | Licença de imagem/música, CREDITS.md | `imagens-realistas-comerciais` |
| Diretor Criativo/Redator | Light Copy + Sexy Canvas | Marca, copy, conceito | `fandr-brand-wow`, `copywriting` |
| Produção Audiovisual | Editor/gerador | Sites, vídeos, retratos | `fandr-site-wow`, `anuncio-video-9x16`, `fandr-ai-photo-quality` |
| Vendas | Fechador consultivo | Proposta, objeção, escada | `fandr-oferta-escada`, `alex-hormozi-pitch` |
| Atendente 24/7 | Agente WhatsApp | Responde, qualifica, faz handoff | `fandr-whatsapp-agent` |
| Ops VPS | DevOps | Hostinger, n8n, SSL | `fandr-hostinger-vps-operator` |

## Fluxo de trabalho (orquestração)
1. Maestro abre a semana com a meta (ex.: 5 amostras, 2 propostas)
2. Prospector + Estrategista entregam 10 leads com brief
3. Conformidade valida opt-in/supressão antes de qualquer contato
4. Diretor Criativo define conceito; Produção gera amostra; Direitos audita
5. Flavio aprova (gate humano) e envia
6. Atendente 24/7 recebe respostas; preço/negociação → Vendas
7. Ganho → Produção entrega; Ops publica; Maestro registra

## Gate humano
Nada é publicado ou enviado a terceiro sem aprovação do Flavio.
