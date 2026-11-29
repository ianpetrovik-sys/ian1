# BODY CODE — Ecossistema de Biomecânica e IA
**Tipo:** projeto iniciado (proposta formal 16/09/2026; sem execução) · **Prioridade:** ACELERAR o MVP técnico (é o objetivo de longo prazo declarado: visão computacional para avaliação e prescrição)

## 1. Escopo
Taxonomia **PAC (Perception, Assessment, Coaching)** com visão computacional markerless de câmera única. Cliente-alvo citado: **Box Cross 300**. Squad original: Zaia (WhatsApp 24/7), Analista Biomecânico, Prescrição Adaptativa, CRM/Retenção, com Human-in-the-Loop.
Material relacionado: relatórios "Análise Biomecânica Plantar" (Arch Index 0.32) e "Análise Biomecânica Detalhada da Marcha Funcional".

## 2. Preços (proposta)
B2C R$ 800–2.500/ano · B2B setup R$ 2.000–5.000 · B2B recorrência R$ 500–1.500/mês.

## 3. Arquitetura MVP (proposta técnica)
Vídeo do celular (lateral/frontal, 30–60 fps) → pose estimation (MediaPipe Pose/BlazePose ou RTMPose) → filtragem (Savitzky-Golay/One-Euro) → ângulos articulares e cinemática (agachamento: profundidade, valgo dinâmico de joelho via FPPA, inclinação de tronco; corrida/marcha: cadência, tempo de contato aproximado) → relatório PDF/HTML → revisão humana (CREF) → prescrição.
**Limites honestos:** câmera única 2D tem erro de vários graus vs. sistemas 3D com marcadores, maior no plano transverso; usar para triagem e acompanhamento intra-sujeito, não diagnóstico. Validar contra goniômetro/app de referência em 10 sujeitos antes de vender.

## 4. Regras
LGPD (dado de saúde = sensível: consentimento específico, armazenamento criptografado, exclusão a pedido). Human-in-the-loop obrigatório na prescrição. Sem promessa de prevenção de lesão.

## 5. Público
Boxes de CrossFit/academias (B2B) e atletas amadores (B2C). Primeiro alvo: Box Cross 300.

## 6. Fonte
Drive "Proposta do Projeto BODY CODE: Ecossistema de Biomecânica e IA".

## 7. Próximas 3 ações
1. Script Python que mede valgo de joelho e profundidade de agachamento a partir de 1 vídeo — 1 h.
2. Gravar 5 agachamentos próprios ou de voluntário e gerar relatório HTML — 30 min.
3. Levar o relatório-amostra ao Box Cross 300 (Cavalo de Troia) — 30 min.
