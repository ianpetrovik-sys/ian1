# Skill: travar-bpm-atempo
**Status:** nova (aplicação de `suno-qa`) · **Projeto:** p09-pacote-cadencia

## Objetivo
Travar BPM exato e gerar contagem de 8 cliques.

## Gatilhos (triggers)
- Take novo do Suno

## Instruções passo a passo
1. Medir BPM real
2. `atempo=ALVO/REAL` (±5%)
3. Remedir; deriva < 100 ms
4. Gerar clique sincronizado (sox/ffmpeg sine 1 kHz 30 ms) nos 8 primeiros tempos
5. Exportar as duas versões

## Regras / restrições
- Acima de ±5% → novo take

## Formato de saída
Arquivos + relatório de medição.
