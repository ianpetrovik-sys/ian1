# Skill: anuncio-video-9x16
**Status:** existente (fonte: `anuncio-video-9x16`) · **Projeto(s):** avatares-sexy-canvas, anuncio-local, fandr-sites, canais de música (Shorts)

## Objetivo
MP4 vertical 1080×1920 de 8 s com motion design (HTML+GSAP → HyperFrames), custo zero de crédito de IA.

## Gatilhos
- "vídeo de anúncio", "Reels", "Stories", "vídeo 9:16", "amostra em vídeo para o lead".

## Instruções passo a passo
1. Chromium via `@sparticuz/chromium`; `gsap@3.14.2` local.
2. `npx hyperframes@0.8.93 init ad --example blank --resolution portrait --non-interactive`.
3. `index.html`: raiz `data-composition-id="main" data-duration="8" 1080×1920`; cada elemento `class="clip" data-track-index` único; timeline pausada em `window.__timelines["main"]`.
4. Render: `HYPERFRAMES_BROWSER_PATH=$CHROME npx hyperframes@0.8.93 render -o anuncio.mp4 --quality looks`.
5. Extrair frame em 6 s com ffmpeg e conferir texto/acentos/cortes.
6. Roteiro de 8 s: 0,2 kicker (cidade) · 0,4 título · 1,6 subtítulo · 2,2 produto · 4,2 CTA com pulso · 5,0 marca.

## Regras / restrições
- Área segura: 90 px laterais, 250 px topo, 300 px base. 1 título (≤6 palavras), 1 subtítulo, 1 CTA.
- Sem emoji (sai quadrado) → SVG inline. Fotos e GSAP sempre locais (CDN bloqueado).
- Não gera vídeo realista (para isso: Flow/Veo ou Higgsfield).
- Nunca inventar preço/promoção/depoimento.

## Formato de saída
`anuncio.mp4` + frame de verificação + link wa.me com mensagem pronta.
