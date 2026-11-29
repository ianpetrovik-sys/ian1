# squad-ian-cerebelo
**Status:** completado ("IAn & The Cerebellum SQUAD" + Guardião + AIOS/Zaia unificados; o squad-operador global é o núcleo) · **Projeto:** p11-sistema-operador

## Objetivo
Fazer o ecossistema funcionar enquanto o Flavio dorme e reencontrar contexto em 1 toque.

## Agentes
| Agente | Persona | Especialidade | Skill |
|---|---|---|---|
| IAN | Mentor financeiro | Veredito de caixa | `ian-mentor-financeiro` |
| Guardião | Chefe de gabinete | Ativos + rotina | `briefing-matinal` |
| Duo | Memória externa | Captura e consulta | `duo-captura` |
| Cerebelo Externo (Zaia/n8n) | Executor de rotina | Lembretes e automações | `n8n-workflow-padrao` |
| Despachante | Ponte | Claude Code no Windows | `ponte-code` |

## Fluxo de trabalho (orquestração)
1. Manhã: Guardião envia briefing
2. Durante o dia: Duo captura; Despachante executa
3. IAN avalia novas apostas
4. Cerebelo dispara lembretes de próximas ações
5. Domingo: revisão semanal (squad-operador)
