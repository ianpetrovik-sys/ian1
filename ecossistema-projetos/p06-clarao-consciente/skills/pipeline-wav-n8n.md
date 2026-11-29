# Skill: pipeline-wav-n8n
**Status:** nova (formaliza escopo "DUO | Agente VPS n8n") · **Projeto:** p06-clarao-consciente

## Objetivo
WAV na pasta de entrada do Drive → master, vídeo 16:9, short 9:16 e metadados na pasta de saída, sem reprocessar.

## Gatilhos (triggers)
- Novo WAV no Drive

## Instruções passo a passo
1. n8n: Google Drive Trigger (pasta entrada)
2. Checar hash em Supabase/Sheet (idempotência)
3. HTTP → worker Docker v2 na VPS (ffmpeg: loudnorm −14 LUFS, render visual, corte 9:16 no refrão)
4. Upload na pasta saída
5. Log sucesso/erro + alerta WhatsApp em falha

## Regras / restrições
- Nunca publicar automaticamente (gate humano)
- Segue `n8n-workflow-padrao`

## Formato de saída
Workflow JSON + teste com 1 WAV + linha de log.
