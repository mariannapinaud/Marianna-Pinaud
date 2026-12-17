---
name: processo
description: Transformar uma tarefa em processo passo a passo, com o print de cada passo, a partir de uma gravação de tela em que a pessoa faz a tarefa falando o que faz (ou de um áudio ou relato). O processo aprovado vira guia para a equipe ou, se tudo acontece no computador, um atalho que o Claude roda. Use quando a pessoa disser /processo, passo a passo, gravei a tela, ensinar alguém a fazer, documentar uma tarefa ou passar uma tarefa para alguém.
---

Chame a ferramenta `agente_equipe` do conector Time de Agentes e siga as tarefas 8 e 9 do manual que ela devolver.

- Se a pessoa não apontou o vídeo, procure a gravação mais nova em `trabalho/brutos/` (vídeos .mp4 ou .mov) e confirme se é essa. Pule `trabalho/brutos/whatsapp/`.
- O programa fica em `.programas/ferramentas/equipe/` e usa a transcrição do programa de vídeo; se faltar, diga em uma frase o que é e o espaço que ocupa e peça o "sim".
- Antes de escrever, pergunte que passo dá para eliminar. Confira cada print (o borrão no dado de cliente) antes de mostrar.
