# Skill: pose-estimation-markerless
**Status:** nova · **Projeto:** p14-body-code

## Objetivo
Extrair keypoints e ângulos articulares de vídeo de celular.

## Gatilhos (triggers)
- Vídeo de avaliação recebido

## Instruções passo a passo
1. Checar enquadramento (corpo inteiro, câmera fixa, altura do quadril, plano correto)
2. MediaPipe Pose (33 pontos) com `model_complexity=2`
3. Filtrar séries (One-Euro)
4. Calcular ângulos (joelho, quadril, tornozelo, tronco) e FPPA
5. Detectar repetições pelo mínimo da altura do quadril

## Regras / restrições
- Rejeitar vídeo com oclusão > 20% dos frames
- Reportar incerteza

## Formato de saída
CSV de ângulos por frame + métricas por repetição.
