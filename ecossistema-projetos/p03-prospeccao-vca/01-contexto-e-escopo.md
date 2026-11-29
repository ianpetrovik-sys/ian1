# Presença Digital VCA — "Método Páginas: achar → refazer → subir → ofertar"
**Tipo:** projeto iniciado · **Status:** PAUSADO (documentação v1.1–1.2 de mar/2026; sem evidência de operação ativa) · **Prioridade:** MANTER (reativar como degrau 1 da escada FANDR)

## 1. Escopo
Produto: "Presença digital (GMN Pro / Landing Page / Combo)". Ticket **R$ 197–397**. Canal: WhatsApp via Evolution API. IA: OpenAI gpt-4o-mini ("Agente FRB"). Método (skill `metodo-paginas-dinheiro-hostinger`): achar negócios bem avaliados com site fraco → refazer com conteúdo real → subir demo na Hostinger → ofertar com mensagem curta e link.

## 2. Números
93 contatos · 8 workflows n8n · Supabase. Playbook Cavalo de Troia: "30 a 40 abordagens manuais por dia → 3 a 5 conversas reais → 1 a 2 fechamentos por semana".

## 3. Regras
- Qualificação: nota ≈ 4,7+, bom volume de avaliações; descartar site moderno (registrar motivo). Até 10 leads em 25 resultados.
- Conteúdo real; demo identificada como não oficial; não alterar site oficial sem permissão.
- Sem preço no 1º contato; opt-out; limite de volume.
- Status: encontrado → em análise → demo pronta → publicado → contatado → respondeu → ganho/descartado.
- Credenciais `HOSTINGER_*` só em `.env`.

## 4. Stack
n8n (8 workflows), Supabase, Evolution API, gpt-4o-mini, Hostinger (SFTP), Canva Pro (artefatos do Cavalo de Troia), Google Maps.

## 5. Fontes
Drive: README_SISTEMA.md (v1.1, 25/03/2026), MAPA_DO_SISTEMA.md (v1.2), SETUP_PROSPECCAO_VCA.md, "PRD: Agência Híbrida de IA (Operação VCA)", "Plano Marketing Vitória da Conquista", "Playbook Cavalo de Troia prospecção manual com artefatos no Canva Pro" (03/11/2026). Skill `metodo-paginas-dinheiro-hostinger`.

## 6. Lacunas
Estado real dos 8 workflows desconhecido (verificar na VPS). Os 93 contatos precisam de checagem de opt-in antes de qualquer reabordagem.

## 7. Próximas 3 ações
1. Inventariar os 8 workflows no n8n (ativos/quebrados) — 30 min (skill `inventario-n8n` de i01).
2. Rodar o prompt de prospecção para 1 nicho (ex.: nutricionistas VCA) → 10 leads — 1 h.
3. 1 demo publicada + 1 mensagem enviada — 1 h.
