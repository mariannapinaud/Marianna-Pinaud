---
name: proposta
description: Montar a proposta comercial em páginas e em PDF a partir da reunião de venda (gravação, transcrição ou conversa exportada), com a mensagem para mandar junto; também proposta mensal, ajuste depois da apresentação, contrato e aditivo. Use quando a pessoa disser /proposta, monta a proposta, proposta da reunião ou contrato.
---

Chame a ferramenta `comercial_proposta` do conector Time de Agentes e siga o manual que ela devolver.

- Se a pessoa disse de qual cliente é, comece por ele. Se não disse, procure a reunião de venda mais nova em `trabalho/brutos/` (gravação, transcrição ou conversa exportada) e, com o Google Drive conectado, a transcrição mais nova do Meet, e pergunte se é essa.
- O molde e o gerador de PDF ficam em `.programas/ferramentas/proposta/`; se a pasta não existir, chame `baixar_kit` primeiro.
