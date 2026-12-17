---
name: reuniao
description: A reunião vira tudo resolvido. Acha a transcrição (Meet no Google Drive, Wispr Flow, Tactiq ou a gravação), escreve a ata, separa as tarefas da dona e de cada pessoa, sobe no planner com o sim e avisa cada pessoa no WhatsApp. Use quando a pessoa disser /reuniao, acabou a reunião, sobe as tarefas da reunião, ata, o que ficou da reunião ou avisa a equipe.
---

Chame a ferramenta `organizacao_reuniao` do conector Time de Agentes e siga o manual que ela devolver.

- Se o registro `trabalho/organizacao/reunioes/lidas.md` tem reunião "aguardando o sim" (a rotina já preparou), comece por ela: mostre a lista pronta e siga do "sim".
- Se a pessoa disse qual reunião, comece por ela. Se não disse, procure a mais nova que ainda não está em `trabalho/organizacao/reunioes/lidas.md` (no Google Drive, no Wispr Flow, no Tactiq e em `trabalho/brutos/`) e pergunte se é essa.
- O programa de avisos fica em `.programas/ferramentas/avisos/`; se a pasta não existir, chame `baixar_kit` primeiro.
