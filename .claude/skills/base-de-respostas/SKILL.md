---
name: base-de-respostas
description: Montar ou refazer a base de respostas do atendimento: a primeira, pelas fichas e pelo site, ou a do mês, tirada das conversas exportadas do WhatsApp (com os áudios e os nomes trocados antes da leitura), com o que mais gente pergunta, o que ficou sem resposta, o tempo de resposta e as promessas em aberto. Use quando a pessoa disser /base-de-respostas, base de respostas, o que meus clientes mais perguntam ou exportei as conversas do WhatsApp.
---

Chame a ferramenta `atendimento_base` do conector Time de Agentes e siga o manual que ela devolver.

- Se já há export em `trabalho/brutos/whatsapp/`, comece por ele. Nunca abra o export antes de o programa trocar os nomes.
- Se não há, ofereça as duas: a primeira base agora, pelas fichas e pelo site, ou o passo a passo para exportar as conversas do mês.
- Os programas ficam em `.programas/ferramentas/conversas/` e `.programas/ferramentas/video/`; se a pasta não existir, chame `baixar_kit` primeiro.
