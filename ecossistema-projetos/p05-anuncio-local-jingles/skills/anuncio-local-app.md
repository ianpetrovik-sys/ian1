# Skill: anuncio-local-app
**Status:** existente (repo `ian1/anuncio-local`) · **Projeto:** p05-anuncio-local-jingles

## Objetivo
Gerar pacote completo (letra, prompt Lyria, prompts Veo, template de vídeo) a partir do nome do negócio.

## Gatilhos (triggers)
- "faz o jingle do X", "anúncio com música para o Y"

## Instruções passo a passo
1. `cp .env.example .env` e preencher (ou modo demo)
2. `node server.mjs` → http://localhost:5180 no Chrome
3. Buscar negócio, conferir avaliações
4. Gerar criativo; copiar prompts para Flow e Lyria
5. Importar clipes e música; escolher template; exportar MP4

## Regras / restrições
- Chaves só no .env
- Não automatizar o Flow

## Formato de saída
MP4 1080×1920 + texto da letra + prompts usados.
