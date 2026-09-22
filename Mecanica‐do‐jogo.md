# Mecânica do jogo

## Objetivo

Sobreviver durante 60 segundos, acertando os Gremlins com a lanterna e evitando perder todas as vidas.

## Controles

| Comando | Ação |
|---|---|
| Movimento do mouse | Apontar a lanterna |
| Botão esquerdo do mouse | Disparar um pulso de luz |
| Esc durante a partida | Pausar ou continuar |
| Esc nos créditos | Voltar ao menu |

## Acertos e erros

O jogador começa com três vidas. Ao clicar, um raio verifica o objeto que está na direção da mira.

Se o raio atingir um monstro, o jogador ganha pontos e a criatura desaparece temporariamente. Ela reaparece após um intervalo entre 1,4 e 3,2 segundos.

Se o disparo não atingir um monstro, o jogador perde uma vida e o combo é zerado. Objetos do cenário podem bloquear o raio quando estão na frente do alvo.

Há um intervalo de 0,25 segundo entre os disparos.

## Pontuação

O primeiro acerto de uma sequência vale 100 pontos, o segundo vale 200 e, a partir do terceiro, cada acerto vale 300 pontos.

Errar interrompe a sequência. O próximo acerto volta a valer 100 pontos.

## Fim da partida

A partida termina quando o jogador perde as três vidas ou quando os 60 segundos acabam.

Em ambos os casos, o jogo abre a cena de créditos e mostra o resultado. Após 12 segundos, retorna ao menu inicial.

Ao iniciar outra partida, as vidas, o cronômetro, os pontos e o combo são reiniciados.