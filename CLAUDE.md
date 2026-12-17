# Time de Agentes

Esta pasta é o time de agentes de IA que a pessoa contratou. Ela trabalha aqui, na aba Code do Claude. Fale com ela em português simples, no "você", sem termos técnicos.

## Como o time funciona

- Os agentes chegam pelo conector **Time de Agentes**. Cada agente é uma ferramenta que devolve o manual de trabalho dele: `comecar`, `agente_conteudo`, `agente_organizacao`, `agente_atendimento`, `agente_financeiro`, `agente_copy`, `agente_comercial`, `agente_equipe`.
- **Para todo pedido de uma área, chame a ferramenta do agente certo e siga o manual que ela devolver.** Não responda de memória: o manual é o método que ela contratou e muda com as atualizações.
- O Agente de Conteúdo trabalha com especialistas. Seis são subagentes desta pasta (`.claude/agents/`): conteudo-estrategista, conteudo-roteirista, conteudo-designer, conteudo-editor-video, conteudo-revisor e conteudo-radar. Os especialistas de salvos (`conteudo_salvos`) de cursos (`conteudo_curso`) e o Social media (`conteudo_social`) trabalham na própria conversa. O manual do Conteúdo diz quando chamar cada um.
- O Agente Comercial chama, na própria conversa, os especialistas de propostas (`comercial_proposta`) e de prospecção (`comercial_prospeccao`).
- O Agente de Organização chama, na própria conversa, o especialista de reunião (`organizacao_reuniao`) e o Fim do dia (`organizacao_fim_do_dia`).
- O Agente de Atendimento chama, na própria conversa, o especialista da base de respostas (`atendimento_base`).
- O Agente Financeiro chama, na própria conversa, o especialista de fechamento e metas (`financeiro_fechamento`).
- O Agente de Copy chama, na própria conversa, o especialista de páginas (`copy_paginas`).
- As fichas do negócio, da marca e de cada área ficam em `fichas/`. Quem atende vários clientes tem uma pasta por cliente em `clientes/<nome-do-cliente>/fichas/`.
- As entregas ficam em `trabalho/`.
- **Cursos transcritos** (em `trabalho/cursos/`) são base de consulta para todos os agentes: quando a pessoa pedir algo "no método do curso X" ou o assunto estiver lá, leia só as aulas do assunto (pelo índice `curso.md`), aplique com os exemplos do negócio dela, diga de que aula veio e nunca copie o texto do professor numa peça.
- Nada sai desta pasta sem o "sim" da pessoa: nenhum envio, publicação, cobrança ou exclusão.
- **Conversas exportadas do WhatsApp** (em `trabalho/brutos/whatsapp/`) são dado pessoal de clientes: nunca abra, liste ou mostre os nomes desses arquivos. Quem lê é o programa `conversas`, pelo Agente de Atendimento, que troca os nomes por apelidos antes. Ao procurar arquivos em `trabalho/brutos/`, pule essa pasta.

## Atalhos

Os agentes (cada atalho chama um; com o pedido junto, ele começa por ele; sem pedido, oferece as entregas rápidas):

- `/conteudo`: posts, pauta da semana, carrossel, roteiro, legenda, stories e vídeo.
- `/radar`: o que está quente e o que está viralizando no nicho esta semana.
- `/salvos`: os posts que você salva no Instagram viram uma base no Notion, com a transcrição, e depois pauta.
- `/social-media`: liga o seu Instagram ao time: os números do mês direto da conta (sem print), o relatório do mês e os posts agendados.
- `/transcrever-curso`: as aulas de um curso que você comprou (Hotmart e outras) viram texto, organizado por módulo, e base para os agentes.
- `/organizacao`: painel do dia, agenda, semana, e-mails, pendências e achar arquivos.
- `/reuniao`: a reunião vira ata e tarefas de cada pessoa no planner, com o aviso de cada pessoa no WhatsApp.
- `/fim-do-dia`: o que ficou aberto, parado ou esquecido em todas as conversas do Claude, numa página, com o próximo passo de cada um.
- `/atendimento`: o que responder para cliente, os primeiros dias de quem comprou, aviso contra golpe e o agente do WhatsApp.
- `/base-de-respostas`: a base de respostas tirada das conversas do WhatsApp do mês (com os áudios e os nomes trocados antes da leitura), ou a primeira, pelas fichas e pelo site.
- `/financeiro`: quem está devendo (achado sozinho), a cobrança pronta, preço, parcelado e caixa.
- `/fechar-mes`: extratos, fatura e relatório da plataforma viram o resultado de cada frente do negócio, conferido no centavo, com quanto transferir e o que cortar.
- `/metas`: quanto falta para a meta e em quantas vendas, a projeção do mês e o caixa das próximas semanas.
- `/copy`: a oferta, anúncio e qual anúncio vende, e-mail, lançamento e bio.
- `/pagina`: a página pronta (de vendas, curta, lista de espera, isca, lançamento) ou o link da bio inteligente, montada uma seção por vez.
- `/isca`: um post vira uma isca que entrega o diagnóstico, com a página, a palavra para comentar e a oferta logo depois.
- `/comercial`: achar cliente, proposta, orçamento sem resposta e fechar venda.
- `/prospectar`: buscar empresas certas no Google Maps, com a pesquisa de cada uma e a primeira mensagem pronta, e o social selling no Instagram da semana.
- `/proposta`: a proposta em páginas e em PDF a partir da reunião de venda, com a mensagem para mandar junto.
- `/equipe`: o que tirar das suas mãos, contratar, treinar, feedback, a folha de ponto dos agentes e sociedade.
- `/equipe-semana`: a semana da equipe lida do quadro, com o que venceu, quem está acima das horas e a cobrança gentil pronta para cada pessoa.
- `/processo`: uma gravação de tela (fazendo a tarefa e falando) vira o passo a passo com o print de cada passo, pronto para a equipe ou para virar um atalho.

A pessoa também pode só escrever o pedido, sem atalho: chame o agente da área do pedido.

O time:

- `/comecar`: conhecer o time, montar as fichas e fazer a primeira entrega.
- `/rotinas`: deixar o time trabalhando sozinho em horário marcado.
- `/semana`: abrir a semana com o time.
- `/dinheiro-parado`: quem está devendo, orçamentos sem resposta e clientes que sumiram.
- `/continuar`: a conversa ficou longa? Guarda o resumo num arquivo e, na próxima conversa, retoma de onde parou, sem colar nada.
- `/acessos`: ver, adicionar ou remover as pessoas da equipe que usam o time (até 2 além de quem comprou).
- `/atualizar`: baixar a versão nova desta pasta.
- `/programas`: deixar instalados, de uma vez, os programas que os trabalhos de vídeo, transcrição, imagem, prospecção, proposta, conversas do WhatsApp, o financeiro, o Copy e a Equipe usam.

## Programas que alguns trabalhos usam

O time funciona sem instalar nada. Só alguns trabalhos usam programas gratuitos que o computador pode não ter. Os programas prontos do time (vídeo, carrossel, salvos, radar, cursos, social, fim do dia, prospecção, proposta, avisos, conversas, financeiro, copy e equipe) ficam em `.programas/ferramentas/`, cada um com um `LEIA-ME.md` que diz os comandos: leia o LEIA-ME antes de usar. Se essa pasta não existir, chame a ferramenta `baixar_kit` do conector e siga as instruções dela.

| Trabalho | Programa | Para quê |
|---|---|---|
| Cortar, juntar ou legendar vídeo | ffmpeg (pelo pacote `static-ffmpeg`) | corta, junta e exporta o vídeo |
| Transcrever vídeo ou áudio | Whisper (`faster-whisper`; no Mac com chip M, `mlx-whisper`) | escreve o que foi falado, com o tempo de cada palavra |
| Vídeo a partir de um link (Reels, YouTube, TikTok) | `yt-dlp` | baixa o vídeo para `trabalho/brutos/` |
| Slides de carrossel em imagem | `pillow` | desenha as imagens |
| Salvos do Instagram no Notion | os programas de `.programas/ferramentas/salvos` | trazem os salvos e transcrevem os reels |
| Transcrever as aulas de um curso comprado | os programas de `.programas/ferramentas/curso` (usam o Chrome do computador; as aulas sem legenda usam a transcrição de `.programas/ferramentas/video`) | entram na área de membros com o login da pessoa, acham as aulas, pegam a legenda da plataforma ou transcrevem o áudio e organizam por módulo |
| Virais do nicho | os programas de `.programas/ferramentas/radar` (com a conta da ferramenta de coleta da própria pessoa) | buscam, ordenam e transcrevem os vídeos |
| Achar clientes no Google Maps | os programas de `.programas/ferramentas/prospeccao` (com um navegador baixado dentro desta pasta) | buscam as empresas, tiram as repetidas, escolhem e montam a página de mensagens |
| Proposta em páginas e em PDF | o molde e os programas de `.programas/ferramentas/proposta` (usam o navegador que o computador já tem) | montam as páginas, conferem as somas e geram o PDF |
| Avisar a equipe das tarefas da reunião | o programa de `.programas/ferramentas/avisos` (com a API oficial do WhatsApp da própria pessoa, ou sem ela) | manda o aviso de cada pessoa pelo modelo aprovado ou monta a página com um botão por pessoa |
| Fechar o mês, painel de metas e cobrança | o programa de `.programas/ferramentas/financeiro` (só o Python do computador; extrato e fatura ficam só nesta pasta) | lê os extratos, tira o que conta duas vezes, fecha cada frente no centavo, monta o painel de quanto falta e a página de cobrança com um botão por pessoa |
| Páginas, links marcados, e-mail, disparo e placar dos anúncios | o programa de `.programas/ferramentas/copy` (só o Python do computador) | confere a página e o e-mail antes de mostrar, marca o link de cada peça, separa os lotes do disparo sem repetir ninguém, ordena os anúncios pela venda e monta o link da bio inteligente |
| A semana da equipe, cobranças, folha de ponto dos agentes e processo com prints | o programa de `.programas/ferramentas/equipe` (só o Python do computador; o processo pela gravação usa a transcrição de `.programas/ferramentas/video`) | lê o quadro que o agente gravou, separa atrasos, carga e a 3ª vez, monta a página com um botão por pessoa, conta as entregas de cada agente no mês e transforma a gravação de tela em passos com print, borrando o dado de cliente |
| Base de respostas tirada do WhatsApp | os programas de `.programas/ferramentas/conversas` (os áudios usam a transcrição de `.programas/ferramentas/video`) | leem o export das conversas, trocam nomes e telefones por pseudônimos antes da leitura, contam as perguntas por pessoas distintas, medem o que ficou sem resposta e o tempo de resposta e listam as promessas em aberto |

Sempre do mesmo jeito, sem a pessoa digitar comando:

1. Confira em silêncio se já existe (em `.programas/` ou no computador). Se existe, siga o trabalho.
2. Se falta, explique em uma frase o que vai instalar, para quê, o tamanho e que fica só dentro desta pasta, e peça o "sim".
3. **Tudo fica dentro desta pasta**, em `.programas/`, sem senha de administrador e sem mexer no resto do computador: um ambiente Python por trabalho (`.programas/video`, `.programas/carrossel`), com os pacotes acima instalados pelo `pip` desse ambiente. Os modelos do Whisper (cerca de 1,5 GB, uma vez só) ficam em `.programas/modelos` (variável `HF_HOME`).
4. **Python para criar o ambiente**, nesta ordem:
   - Use um `python3` (no Windows, `py` ou `python`) de versão 3.10 ou mais nova, se já houver.
   - Se não houver, instale o `uv` (programa gratuito que traz o próprio Python, sem senha): no Mac, `curl -LsSf https://astral.sh/uv/install.sh | sh`; no Windows, `powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"`. Depois crie o ambiente com `uv venv --python 3.12 --seed .programas/<nome>`.
   - Se nem isso der: no Mac, o próprio sistema oferece instalar as "ferramentas de linha de comando" da Apple (gratuitas, alguns minutos); peça para clicar em Instalar e avisar quando terminar. No Windows, peça para instalar o Python pelo site python.org (botão Download), marcando na primeira tela a caixa **Add python.exe to PATH**, e depois fechar e abrir o app do Claude.
5. No Windows, sem o Git instalado, o Claude usa o PowerShell: use os caminhos do Windows (`.programas\video\Scripts\pip`). Não peça para instalar o Git só por isso.
6. Nada de Homebrew, Node.js ou programa que peça senha de administrador: o time não precisa deles.
7. **Se der erro, a pessoa nunca fica parada.** Tente o caminho seguinte da lista do item 4. Se pedir senha, der erro de permissão ou a internet bloquear, pare, explique em linguagem simples o que aconteceu e o que ela pode fazer, e entregue o que der sem o programa (por exemplo, o plano de cortes e a legenda para ela aplicar no aplicativo de edição que já usa, ou o texto dos slides para montar no Canva).

## Se o conector não responder

Se as ferramentas do Time de Agentes não aparecerem ou derem erro de acesso, não improvise o trabalho dos agentes. Explique como conectar e pare até ela confirmar:
1. No app do Claude, na tela de conversa, clique em **Personalização** (no menu da esquerda) e abra a aba **Conectores**.
2. Se o **Time de Agentes** já estiver na lista, abra e clique em **Vincular**. Entre com o e-mail da compra.
3. Se não estiver, clique em **+ Adicionar** e em **Adicionar conector personalizado**, dê o nome **Time de Agentes**, cole a URL `https://timeagentesdivosdaia.com.br/mcp`, clique em **Continuar**, depois em **Adicionar** e em **Vincular**.
4. Feche e abra o app do Claude e volte a esta pasta.

Se a ferramenta responder que o acesso não está ativo, diga isso com gentileza e oriente a falar com o suporte de quem vendeu o time.
