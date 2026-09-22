# Conceitos utilizados

## Interação via teclado e mouse

O mouse controla a direção da lanterna, e o botão esquerdo permite disparar a luz. A tecla Esc pausa e retoma a partida.

A leitura dos comandos utiliza o Input System do Unity.

## Colisões

O chão, as caixas, os móveis e as partes dos monstros possuem colliders.

Nas caixas, as colisões impedem que atravessem o chão. Nos monstros e no cenário, os colliders também permitem que o raycast identifique o objeto atingido.

## Física

As caixas possuem Rigidbody, permitindo que sejam afetadas pela gravidade e pelas colisões.

Quando um disparo atinge um objeto com Rigidbody, ele recebe um impulso no ponto atingido. Isso permite movimentar as caixas e influenciar o movimento da placa.

## Junções

Uma placa do celeiro utiliza HingeJoint, que funciona como uma dobradiça.

Essa junção mantém a placa presa por um ponto e permite que ela balance, respeitando limites de rotação. O script PlacaPendurada aplica um impulso inicial para iniciar o movimento.

## Raycast

Foi escolhido o exemplo que aponta o raio pela posição do mouse:

```csharp
Ray ray = Camera.main.ScreenPointToRay(Mouse.current.position.ReadValue());
```

O método ScreenPointToRay cria um raio da câmera passando pela posição do cursor. A leitura Mouse.current.position.ReadValue() é usada porque o projeto utiliza o novo Input System.

Depois, Physics.Raycast verifica o primeiro colisor atingido:

```csharp
if (Physics.Raycast(ray, out RaycastHit impacto, 40))
{
    // Verifica se o objeto atingido é um monstro.
}
```

Se o objeto for um monstro, o disparo conta como acerto. Caso contrário, conta como erro.

## Iluminação

A lanterna utiliza uma luz do tipo Spot, que produz um foco direcionado. Sua direção acompanha a mira, e sua intensidade aumenta brevemente durante o disparo.

O cenário também possui uma luz azul próxima à janela e uma luz quente para iluminar o ambiente.

A luz cria o efeito visual da lanterna; a detecção do acerto é feita pelo raycast.

## Orientação a objetos

O código foi dividido em classes com funções diferentes:

- **Partida:** controla vidas, tempo, pontuação e combo.
- **Monstro:** controla o desaparecimento e o reaparecimento de cada criatura.
- **JogoGremlins:** recebe os comandos, verifica os disparos e controla a troca de cenas.
- **InterfaceJogo:** atualiza os textos e a mira da interface.
- **Celeiro:** guarda as referências da câmera e da lanterna.
- **PlacaPendurada:** inicia o movimento da placa.

Cada monstro é um objeto com seu próprio comportamento. Já os valores da partida são alterados por métodos como Acertar e Errar, evitando que outras classes modifiquem diretamente as vidas e a pontuação. Isso demonstra o uso de encapsulamento.