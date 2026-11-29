# squad-body-code
**Status:** completado (squad original sem engenharia de visão nem QA de dado) · **Projeto:** p14-body-code

## Objetivo
MVP técnico validado e 1º box pagante.

## Agentes
| Agente | Persona | Especialidade | Skill |
|---|---|---|---|
| Zaia 24/7 | Atendente WhatsApp | Coleta de vídeo e agendamento | `evolution-api-whatsapp` |
| Engenheiro de Visão | Cientista de dados | Pose e métricas | `pose-estimation-markerless` |
| Analista Biomecânico | Fisiologista (CREF) | PAC | `avaliacao-pac` |
| Prescritor Adaptativo | Treinador | Plano | `prescricao-adaptativa` |
| Designer de Relatório | Visualização | Relatório | `relatorio-biomecanico`, `dataviz` |
| CRM/Retenção | Gestor de sucesso | Reavaliação e renovação | `crm-leads-planilha` |
| Humano no Loop | Flavio | Aprovação final | — |

## Fluxo de trabalho (orquestração)
1. Zaia recebe vídeo
2. Engenheiro extrai métricas (rejeita vídeo ruim e pede outro)
3. Analista aplica PAC
4. Prescritor monta plano
5. Humano aprova
6. Relatório enviado
7. CRM agenda reavaliação em 4 semanas
