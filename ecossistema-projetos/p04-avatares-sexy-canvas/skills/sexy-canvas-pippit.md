# Skill: sexy-canvas-pippit
**Status:** existente (fonte `sexy-canvas-pippit`) · **Projeto:** p04-avatares-sexy-canvas

## Objetivo
Transformar o prompt do Canvas em amostra real (imagem/vídeo) no Pippit em minutos.

## Gatilhos (triggers)
- "gera a amostra", "manda pro Pippit"

## Instruções passo a passo
1. Resolver chave (env → ~/.pippit/secrets.json); faltou → pedir
2. Upload de fotos reais (`asset_type` 1 vídeo / 2 imagem, ≤200 MB)
3. Avisar crédito e esperar OK
4. `submit_run` com o prompt original intacto
5. `get_thread` a cada 5–10 s até completed/failed/questionário
6. Baixar em `pippit_output/<slug>/`
7. Refinar na mesma thread

## Regras / restrições
- Nunca reescrever o prompt
- Nunca decidir questionário pelo usuário
- Nunca exibir a chave

## Formato de saída
thread_id, run_id, web_thread_link, caminhos locais, status real.
