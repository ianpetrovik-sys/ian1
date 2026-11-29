# Skill: imagens-realistas-comerciais
**Status:** existente (fonte: `imagens-realistas-comerciais`; executa com `nano-banana`, `image-generation-expert`, `asset-isolation`) · **Projeto(s):** fandr-sites, avatares-sexy-canvas, anuncio-local

## Objetivo
Imagens com cara de fotografia profissional, coerentes com o negócio real, sem "cara de IA".

## Gatilhos
- Antes de colocar qualquer imagem em site ou anúncio de cliente.

## Instruções passo a passo
1. Preferência: foto real do cliente → banco livre com licença → IA só para o que não existe.
2. Definir conjunto único: 1 luz, paleta 4–6 cores da marca, 1 lente (35 mm ambiente / 85 mm retrato), 1 tratamento.
3. Prompt: `[sujeito+ação], [ambiente real], fotografia comercial editorial, lente 50/85mm f/2.0, luz natural suave lateral, DOF rasa, textura visível, cores [paleta], composição [terços/espaço p/ texto], sem texto, sem marca d'água` + negativos.
4. Gerar 4 variações, escolher 1, resolução 2× a exibida, WebP/AVIF + srcset + lazy.

## Regras / restrições
- Checklist anti-IA: pele/pelagem sem cera, mãos/patas corretas, olhos simétricos, sombras coerentes, fundo sem objetos derretidos, granulação leve.
- Nunca gerar rosto de "cliente" ou depoimento; nunca sugerir algo falso sobre o negócio.

## Formato de saída
`/assets` (original + otimizada) + `CREDITS.md` + alt text + contact sheet antes de aplicar.
