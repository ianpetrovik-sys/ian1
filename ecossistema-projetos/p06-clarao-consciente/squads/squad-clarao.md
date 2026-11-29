# squad-clarao
**Status:** completado (havia agente Suno e squad editorial isolados; faltava QA, publicação e A/B) · **Projeto:** p06-clarao-consciente

## Objetivo
Sair de 1 para 30 faixas publicadas e descobrir o DNA do canal pela retenção.

## Agentes
| Agente | Persona | Especialidade | Skill |
|---|---|---|---|
| Diretor Criativo | Produtor de brega-calypso/piseiro | Conceito e letra | `clarao-consciente` |
| Agente Suno | Engenheiro de prompt | Geração | `agente-suno-clarao`, `prompts-mestres-musica` |
| QA de Áudio | Técnico | BPM/dicção | `suno-qa` |
| Editor de Shorts | Editor | Corte no refrão | squad global `squad-estudio-musical` |
| Automação | DevOps | Pipeline WAV | `pipeline-wav-n8n` |
| Guardião Ético e de Direitos | Revisor | Matriz ética, covers | Matriz Ética de Criação Musical |
| Editor do Blog | Escritor | Jornada Criativa | `blog-jornada-criativa` |
| Analista A/B | Leitor de retenção | Tese D2 | `revisao-semanal-inventario` |

## Fluxo de trabalho (orquestração)
1. Diretor gera 2 lotes (tese espiritual-energética × tese autoafirmação)
2. Agente Suno + QA
3. Guardião aprova (ética/direitos)
4. Pipeline gera mídia; Flavio aprova
5. 1 Short/dia por 14 dias
6. Analista escolhe a tese vencedora (retenção > 60%, áudio reusado)
