# FANDR — marca/agência criativa com IA + Sites Wow
**Tipo:** projeto iniciado · **Status:** ATIVO (MVP documentado; preços [CONFIGURAR]; skills de site prontas) · **Prioridade:** ACELERAR (escada de receita)

## 1. Definição
"Marca criativa que usa inteligência artificial como infraestrutura para produzir experiências, imagens, vídeos, música, conteúdo e soluções digitais com acabamento humano."
Promessa: "Transformar ideias, histórias e negócios em experiências visuais e digitais com direção criativa, precisão e acabamento de alto padrão."
Arquitetura de nomes: FANDR — Retratos / Vídeos / Música Personalizada / Studio / Client Area. Sub-frentes com pasta própria: `p02-fandr-retratos-ilheus`, `p15-fandr-commerce`.

## 2. Escopo
- **FANDR Sites (Wow):** site premium do briefing ao link em até 2 h (pipeline `fandr-site-wow`): marca → briefing → referência `_vibe-kit` → design system → página → camada wow (efeitos leves → GSAP → hero 3D) → portão wow → Hostinger.
- **Agente de vendas WhatsApp** (CODEX_HANDOFF_WHATSAPP_AGENT.md): mensagem → webhook → backend → LLM → resposta → log, funcionando com o computador desligado. Prioridade declarada: "fazer um único fluxo confiável funcionar".
- **Hotelaria VCA:** dossiê de portfólio audiovisual (DOSSIER-PORTFOLIO-AUDIOVISUAL-HOTELARIA-VITORIA-DA-CONQUISTA.md), leads em "Verificar", nenhum abordado.
- **Operação VPS:** agente "FANDR Hostinger VPS Operator" + skills da API Hostinger (VPS, Domains, DNS, Reach) salvas no Drive.
- **Qualidade de foto:** pasta FANDR_AI_Photo_Quality (AGENTS.md): a foto "precisa parecer uma fotografia real de alto padrão publicitário".

## 3. Premissas
- Marca antes do site ("site wow sem marca vira template bonito").
- Máximo 1 efeito pesado por página; fallback leve no mobile.
- Usar conteúdo real; nunca inventar números, depoimentos ou preços.

## 4. Stack
GroqCloud (inferência) · Evolution API (WhatsApp; avaliar WhatsApp Cloud API oficial para escalar) · FFmpeg/MoviePy · VPS Hostinger com HTTPS · CRM com máquina de estados · HTML/GSAP/Three.js · `_vibe-kit` (32 refs: 12 cruas + 19 design systems) em `C:\Users\mestr\Downloads\Formação AI Designer - Asimov\_vibe-kit` · Asimov Site Downloader · Gem "Estúdio Retrato 5" · kit de 12 módulos MIT (coreyhaines31/marketingskills) + 6 skills próprias em PT.

## 5. Regras de negócio
- Opt-in demonstrável obrigatório para WhatsApp; supressão global (lista de opt-out única).
- Nada de fotos do Google Maps sem licença.
- Link de pagamento só depois de aceite explícito.
- "Sem números inventados."
- Oferta Sites (skill): one-page wow **R$ 997** setup + hospedagem/manutenção **R$ 49/mês** (sempre oferecer) + bônus retrato IA do dono (só com selfie enviada pelo próprio).
- Entrega = link HTTPS + print mobile enviado pelo WhatsApp.

## 6. Público
Negócios locais (Bahia: VCA, Ilhéus) "que querem parecer do tamanho que pretendem ser"; hotelaria de VCA; profissionais de beleza.

## 7. Identidade visual e voz
**Canônico — Brand kit v1.0 (31/08/2026):** Carbon #191A18 · Signal Orange #FF6B2C · Warm Ivory #F7F4EE · Stone #B9B5AE · Graphite #282A27. Proporção 70–80% Carbon/Ivory, 5–10% laranja ("sinal, não decoração"). Manrope (títulos) + Inter (UI), pesos 400/500/600. Grid 12 col, base 8 px. Logo com "F" laranja. Anti-padrões: neon, gradiente roxo/azul, robôs, glassmorphism, "visual template de startup". Copy Light Copy; funil "FANDR Desire Funnel" (inspirado em Sexy Canvas).
**Hipótese divergente (skill fandr-brand-wow, v1):** Onliness "único estúdio de webdesign da Bahia com acabamento de agência internacional, hospedagem e manutenção inclusas"; Trueline "Transformamos negócio local em marca que parece grande, rápido e com IA"; taglines "Parecer grande começa aqui." / "Seu negócio, em outro nível." / "Site que faz dizer uau."; arquétipo Mago + Criador; paleta #0B0B0E/#8B6CFF→#3FD6E0, Syne/Inter/JetBrains Mono → **conflita com o brand kit (ver D1 no índice)**. Voz (vale para ambos): confiantes não arrogantes, visuais não técnicos, diretos não frios. Proibidas: "soluções", "excelência", "qualidade", "inovador", "agregar valor". CTAs: "Quero meu site nesse nível" · "Ver o meu em 48h" · "Chamar no WhatsApp".

## 8. Fontes
Drive: FANDR_BRAND_KIT.md, Relatório MVP FANDR, FANDR — BASE DE CONHECIMENTO COMERCIAL E OPERACIONAL, BLUEPRINT-FANDR-COMMERCE-V2.md, CODEX_HANDOFF_WHATSAPP_AGENT.md, AGENT_HOSTINGER_VPS.md, dossiê hotelaria, pasta FANDR_AI_Photo_Quality. Notion: "FANDR — Prospecção e Leads", "Agência Digital" (Pendente: "Revisar portfólio e próxima oferta comercial"). Skills: fandr-brand-wow (+references/fandr-plataforma.md, pesquisa-branding.md), fandr-site-wow.

## 9. Lacunas
Tabela de preços do MVP [CONFIGURAR]; prazo de 48 h não validado; nenhum site de cliente publicado registrado nas fontes.

## 10. Próximas 3 ações
1. Resolver D1: atualizar `fandr-plataforma.md` para o brand kit canônico (30 min).
2. Fechar a escada de preço (ver skill `fandr-oferta-escada`) e preencher [CONFIGURAR] (30 min).
3. Gerar 1 demo wow para o 1º lead de hotelaria VCA e publicar em subdomínio (2 h).
