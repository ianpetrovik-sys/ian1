# Skill: suno-qa
**Status:** existente (fonte: `suno-qa` + tabela de `prompts-mestres`) · **Projeto(s):** beathoven, clarao-consciente, ohrwurm, pacote-cadencia

## Objetivo
Medir e corrigir faixas do Suno (BPM real, estabilidade, tom, afinação em Hz, tamanho da intro) e travar BPM exato com ffmpeg.

## Gatilhos
- Antes de publicar qualquer faixa ou entregar pacote de cadência. "mede essa faixa", "trava em X BPM".

## Instruções passo a passo
1. Medir BPM por regressão de grade de batidas (librosa beat_track + regressão linear dos onsets), tom, afinação (desvio em cents de 440/432) e segundos até a primeira energia plena.
2. Comparar com o pedido. Desvio típico do Suno: 3–6 BPM para qualquer lado.
3. Corrigir: `ffmpeg -i in.wav -filter:a "atempo=ALVO/REAL" out.wav` (transparente até ±5%; acima → gerar outro take).
4. Remedir. Deriva aceitável < 100 ms ao longo da faixa.
5. Registrar na tabela de medições de `prompts-mestres`.

## Regras / restrições
- Nunca assumir o BPM do prompt.
- Detector pode dobrar/meio-tempo (Clarão: 117,5 vs 235) → conferir de ouvido.

## Formato de saída
Tabela: arquivo · BPM pedido · medido · desvio · tom · Hz · intro (s) · ação (ok/atempo/descartar) + arquivo corrigido.
