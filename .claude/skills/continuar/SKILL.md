---
name: continuar
description: Guardar o resumo de uma conversa longa num arquivo da pasta do time e, na próxima conversa, retomar de onde parou, sem colar nada. Use quando a pessoa disser /continuar, a conversa está longa, vou parar por hoje, continua de onde paramos ou retoma o trabalho.
---

Este atalho tem dois usos. Veja qual é pela conversa.

**Guardar** (esta conversa tem trabalho em andamento):
1. Escreva o resumo abaixo e grave em `trabalho/passagens/AAAA-MM-DD-<assunto>.md`. Se já existe um arquivo do mesmo assunto hoje, acrescente no fim; nunca grave por cima de outro.

```
CONTINUAR · [assunto] · salvo em [data e hora]
Agente: [nome · ferramenta do conector]
Pedido: [1 frase]
Feito: [cada entrega, com o caminho do arquivo]
Pela metade: [o que estava rodando e onde parou]
Decidido com a pessoa: [tom, preço, datas, escolhas]
Depende da pessoa: [o pedido pronto, para ela responder]
Falta, na ordem: [1., 2., 3.]
Arquivos que importam: [caminhos]
Regras que valem aqui:
Primeiro passo da próxima conversa: [1 frase]
```

2. Diga em uma linha onde ficou e que, numa conversa nova, basta digitar `/continuar`.

**Retomar** (conversa nova, sem trabalho em andamento):
1. Leia o arquivo mais recente de `trabalho/passagens/`. Se houver mais de um dos últimos 7 dias, mostre os 3 mais recentes (data · assunto) e pergunte qual.
2. Chame a ferramenta do agente que está no arquivo, leia os arquivos que importam e mostre em 4 blocos curtos: Feito · Pela metade · Depende de você · Falta.
3. Siga do "Primeiro passo", sem pedir para a pessoa repetir nada.
