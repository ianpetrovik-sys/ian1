# Rotinas do Operador — canto, movimento/coordenação, alimentação
**Tipo:** ideia estruturada (não iniciada) · **Origem:** Preferências do operador ("você é o desenvolvedor das rotinas: criatividade, canto, atividade física, alimentação e coordenação motora"). Existem docs privados no Drive (rotina otimizada, metas calóricas, relatórios de fisioterapia neurofuncional de marcha e ataxia) — conteúdo sensível NÃO reproduzido aqui; esta especificação é a camada pública/estrutural.

## Objetivo
Um sistema de rotinas diárias curtas, medidas por evidência pessoal, que treinam coordenação, voz e energia — e que gera dados para BODY CODE, NeuroHabit e Pacote Cadência.

## Proposta de valor
Predição antiga: "meu corpo/cérebro não acompanha". Predição nova: "faço 15 min por dia e vejo números melhorando". Cada sessão gera 1 dado objetivo (tempo, repetições, BPM, nota de voz), que é a evidência contra a predição antiga.

## Escopo funcional (v1 — máximo 3 funções)
1. Movimento + coordenação (15–20 min/dia): equilíbrio estático/dinâmico, marcha com metrônomo (Pacote Cadência 108–118), tarefas de coordenação membro superior, dupla-tarefa progressiva
2. Canto (10 min/dia): aquecimento respiratório, sirenes, afinação contra drone (app de afinador), 1 refrão do Clarão gravado
3. Alimentação (registro, não dieta): 3 âncoras fixas (proteína no café, água, horário do jantar), metas calóricas privadas

## Stack recomendada (reuso de ativos existentes)
- Painel Notion (Duo) com 3 números/dia
- Celular para vídeo (análise com `pose-estimation-markerless` do BODY CODE)
- Afinador/Vocal Pitch Monitor
- Pacote Cadência (metrônomo)
- WhatsApp lembrete via n8n

## Entregáveis
- 3 protocolos de 2 semanas
- Painel de evidência
- Vídeo mensal de marcha/equilíbrio para comparação intra-sujeito

## Métrica de validação (sinal para virar projeto iniciado)
10 de 14 dias executados + melhora em pelo menos 1 número da linha de base em 4 semanas.

## Mecanismo e evidência (modo análise)
- **Treino coordenativo em doença cerebelar:** Ilg et al., 2009 (Neurology 73:1823) — 16 pacientes com degeneração cerebelar, 4 semanas de fisioterapia coordenativa intensiva (3×/semana, 1 h) + treino domiciliar; melhora em escalas de ataxia e marcha, mantida em parte após 1 ano no grupo que seguiu treinando (estudo intrassujeito, sem grupo controle randomizado). Miyai et al., 2012 (Neurorehabil Neural Repair 26:515) — ECR, 42 pacientes com degeneração espinocerebelar, 4 semanas de reabilitação intensiva de equilíbrio/marcha: melhora em SARA e velocidade de marcha; efeito decai em ~12–24 semanas sem manutenção. **Evidência moderada**, e é em doença degenerativa: extrapolar para lesão adquirida pós-imunossupressão é hipótese razoável (mesma via: aprendizado motor com feedback e repetição), não fato.
- **Pista auditiva rítmica:** meta-análise de Ghai et al. 2018 (Parkinson; ver p09) — ganho em velocidade e passada. Em ataxia cerebelar a evidência é menor e mista; usar o metrônomo como ferramenta de autoavaliação, medindo o efeito em você mesmo.
- **Dose prática derivada:** frequência alta e curta (diária, 15–20 min) supera sessão longa esporádica para aprendizado motor; progressão por dificuldade, não por volume.
- **Canto:** evidência de benefício sistêmico é fraca/heterogênea; o que é sólido é treino específico (afinação e controle respiratório melhoram com prática deliberada e feedback). Tratar como habilidade + prazer, não terapia.
- **Metáfora vs dado:** "reprogramar o cerebelo" é metáfora; "repetição com feedback melhora desempenho em tarefa treinada" é dado.
- **Risco concreto (uma linha):** exercícios de equilíbrio sempre com apoio ao alcance da mão (parede/bancada) para evitar queda.

## Próximos passos (3)
1. Definir horário-âncora único (ex.: após o café) — 2 min
2. Linha de base: 1 vídeo de marcha de 10 m + tempo em apoio unipodal (3 tentativas) + 1 gravação de voz — 15 min
3. Primeira sessão de 15 min do protocolo de movimento — 15 min
