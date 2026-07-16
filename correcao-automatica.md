# Correção Automática

## Visão Geral

O motor de correção automática seleciona uma estratégia conforme o tipo da questão.

## Fluxo

1. Receber submissão.
2. Identificar o tipo da questão.
3. Selecionar a estratégia apropriada.
4. Executar a correção.
5. Gerar resultado.
6. Registrar log.

## Strategy Pattern

Cada tipo de questão possui uma estratégia própria de correção. Isso evita colocar regras de correção nos controllers e facilita evoluir cada tipo separadamente.

## Estratégias

### Multiple Choice Strategy

Corrige questões de múltipla escolha comparando a alternativa enviada com o gabarito.

### True/False Strategy

Corrige questões de verdadeiro ou falso.

### Numeric Strategy

Corrige respostas numéricas usando tolerância configurável.

### Short Text Strategy

Corrige texto curto usando normalização de acentos, pontuação e espaços.
