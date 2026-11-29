# Skill: fandr-site-wow
**Status:** existente (fonte `fandr-site-wow`) · **Projeto:** p01-fandr

## Objetivo
Site premium do briefing ao link publicado em até 2 h.

## Gatilhos (triggers)
- "faz o site do fulano", "landing", "portfólio", qualquer página de cliente FANDR

## Instruções passo a passo
1. Marca (pular se já existe)
2. Briefing de 6 itens: negócio/cidade, objetivo, cliente ideal+dor, vibe+efeito, WhatsApp, assets
3. `vibe-ref-picker` → 3 refs
4. `vibe-design-system` → design-system.html
5. `vibe-page-builder` → index.html
6. Camada wow pelo mais leve: efeitos-3d-web (0–7 kb) → gsap-scroll (~60 kb) → hero-3d-organico (~150 kb, só home)
7. Portão wow
8. `deploy-hostinger`

## Regras / restrições
- Máx. 1 efeito pesado; fallback CSS < 768 px
- Zero estilo inventado fora do DS
- GSAP exige `registerPlugin(ScrollTrigger)`
- Link wa.me sempre com 55; SSL antes de enviar

## Formato de saída
Link HTTPS + print mobile + mensagem de entrega no WhatsApp.
