---
name: atualizar
description: Atualizar a pasta do Time de Agentes para a versão nova. Use quando a pessoa disser /atualizar ou atualizar o time.
---

1. Chame a ferramenta `baixar_kit` do conector Time de Agentes.
2. Grave cada arquivo da lista no caminho indicado, dentro desta pasta, por cima da versão antiga. A lista inclui o `.versao-do-time`, com o número da versão: é por ele que os agentes sabem que a pasta está em dia.
3. **Nunca toque em `fichas/`, `clientes/` nem `trabalho/`**: são da pessoa. Só os arquivos da lista mudam.
4. No fim, diga em uma frase o que mudou (o campo "novidades" da resposta) e que os manuais dos agentes já se atualizam sozinhos pelo conector. Normalmente ninguém precisa digitar /atualizar: quando sai versão nova, o primeiro agente chamado atualiza a pasta sozinho.
