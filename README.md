# Movimentação 2D com Pulo — Unity

Atividade de reforço de conteúdo: implementação de movimentação básica (com pulo) de um personagem 2D, usando input do jogador e física via Rigidbody2D.

## O que foi feito

- Personagem 2D com movimento horizontal (esquerda/direita)
- Pulo usando detecção de chão (Ground Check)
- Física aplicada via `Rigidbody2D` (gravidade, colisão)
- Sem animação — apenas movimentação e física, conforme pedido

## Asset pack utilizado

Kenney Platformer Pack (kenney.nl) — assets gratuitos.

## Controles

| Ação | Tecla |
|------|-------|
| Mover | A / D ou setas ← → |
| Pular | Espaço |

## Como rodar

1. Clone o repositório
2. Abra a pasta com o Unity Hub (versão 2022.3)
3. Abra a cena em `Assets/2dplatform/Scenes`
4. Aperte Play

## Estrutura relevante

- `Assets/Scripts/PlayerMovement.cs` — script de movimentação e pulo
