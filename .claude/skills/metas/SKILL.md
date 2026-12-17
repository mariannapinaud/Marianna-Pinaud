---
name: metas
description: O painel de metas do negócio. Quanto falta para a meta do mês e em quantas vendas (qualquer uma das opções fecha), se cabe na agenda, a projeção do fim do mês, o caixa das próximas semanas e um simulador em formulário. Use quando a pessoa disser /metas, quanto falta para a meta, vou bater a meta, quanto preciso vender ou vai faltar dinheiro.
---

Chame a ferramenta `financeiro_fechamento` do conector Time de Agentes e siga a parte do painel de metas do manual que ela devolver.

- Se a pessoa disse a meta, comece por ela. Se não disse, use a da ficha financeira ou pergunte numa frase.
- O programa financeiro fica em `.programas/ferramentas/financeiro/`; se a pasta não existir, chame `baixar_kit` primeiro.
