---
name: fechar-mes
description: Fechar o mês do negócio no centavo. Lê os extratos (OFX, CSV ou PDF), a fatura do cartão e o relatório da plataforma de vendas soltos em trabalho/brutos, e devolve o resultado de cada frente do negócio, quanto transferir e quanto tirar, as cobranças que se repetem e o que cortar. Use quando a pessoa disser /fechar-mes, fecha o mês, quanto sobrou, quanto posso tirar, DRE ou o que dá para cortar.
---

Chame a ferramenta `financeiro_fechamento` do conector Time de Agentes e siga o manual que ela devolver.

- Se a pessoa disse o mês, comece por ele. Se não disse, é o mês que acabou.
- O programa financeiro fica em `.programas/ferramentas/financeiro/`; se a pasta não existir, chame `baixar_kit` primeiro.
- Extrato e fatura são dados bancários: ficam só neste computador. Nunca peça senha de banco.
