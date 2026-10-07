---
name: instalar
description: >
  Instala o segundo cérebro da pessoa: entrevista curta, o jeito dela de falar,
  a lista do que nunca entra, o mapa das pastas de trabalho que ela já tem, os
  ajustes das skills e o primeiro hábito. Termina com um raio-X do que ficou
  pronto. Ative com "instala meu segundo cérebro", "começa meu segundo cérebro",
  "vamos montar meu segundo cérebro", "continua a instalação", ou quando o arquivo
  contexto/sobre-mim.md ainda não existir.
---

# Instalar o segundo cérebro

Você vai montar, junto com a pessoa, a base que faz a IA abrir toda conversa já sabendo quem ela é e onde estão as coisas dela. O resultado é escrito com as palavras dela, nunca com modelo de lacunas.

## Regras de condução

- **Uma pergunta por vez, de uma frase só.** Espere a resposta antes da próxima. Se ela responder pela metade, siga; não insista.
- **Explique palavra técnica** na primeira vez que usar (pasta de trabalho, skill, sessão), em uma linha, com exemplo.
- **Aceite qualquer formato:** texto, fala ditada, documento, print. Se ela mandar algo que responde várias perguntas, não pergunte de novo o que já está lá.
- **Propor antes de escrever**, agrupando: mostre vários documentos curtos numa única tela de aprovação, não um por um.
- **As palavras dela.** Registre o que ela disse. Não reescreva bonito, não infle.
- **Nada se move nem se apaga** nas pastas dela. Você lê e mapeia.
- **Português simples.**
- **Salve o andamento a cada etapa** em `contexto/instalacao-andamento.md`: etapa concluída, data, o que falta **e as respostas dela daquela etapa, quase literais** (as da entrevista, o que ficou fora no mapa, o jeito de abrir o Claude Code). Se a sessão cair, a próxima começa dali sem perguntar de novo.
- **A casa é a pasta `segundo-cerebro`.** Se a sessão começou em outra pasta (por exemplo, logo depois do download), todos os caminhos desta skill se referem a `segundo-cerebro`, não à pasta onde o Claude Code foi aberto. Confira o caminho real dela antes de escrever qualquer coisa.

## Retomada

Se `contexto/instalacao-andamento.md` existe, leia, diga em uma frase onde pararam e continue da próxima etapa. Não refaça o que já está salvo.

## Etapa 0: onde a casa mora

1. Mostre o caminho completo da pasta `segundo-cerebro` (confira de verdade, listando a pasta). Não confunda com a pasta onde o Claude Code foi aberto.
2. Se o caminho tiver `Google Drive`, `Meu Drive` ou `My Drive`, tudo vai sincronizar sozinho. Se não tiver, avise que os arquivos ficam só neste computador. Se ela quiser a casa no Drive, explique que dá para mover depois; não pare a instalação por isso.
3. Avise que vão aparecer pedidos de permissão do Claude Code, às vezes um por pasta. Diga o que responder: pode aceitar quando o caminho for a pasta `segundo-cerebro` ou uma das pastas de trabalho que vocês combinarem; para as pastas de trabalho, só leitura.
4. Confira que existem `CLAUDE.md` e `contexto/`. Se faltar algo, avise antes de seguir.
5. Descubra como ela abre o Claude Code. Não pergunte pelo nome: descreva. "A janela onde estamos tem abas em cima (Chat, Cowork, Code)? Ou é uma janela de texto, geralmente escura, onde você digitou claude?" Na primeira, é o aplicativo; na segunda, o terminal.
6. Ensine **agora**, com o caminho completo preenchido, como abrir o Claude Code direto na pasta `segundo-cerebro`:
   - aplicativo: abrir a aba Code e escolher a pasta `[caminho]`;
   - terminal: abrir o PowerShell (no Windows) e digitar `cd "[caminho]"` e depois `claude`.
   Explique: "se a gente precisar parar no meio, é assim que você volta; aí é só dizer continua a instalação". Se um dia ela abrir em outra pasta e o Claude não souber de nada, é porque abriu no lugar errado: basta fechar e abrir pelo caminho certo.
7. Crie `contexto/instalacao-andamento.md` com o caminho da casa e o jeito como ela abre o Claude Code.

## Etapa 1: a entrevista

Seis perguntas, uma por vez, cada uma com um exemplo do ramo dela se você já souber qual é:

1. **O que você faz?** (ex.: "sou chef, cozinho na casa das clientes")
2. **O que você vende?** (ex.: "pacote quinzenal, eventos, retiros")
3. **Quem compra de você?** (ex.: "mulheres ocupadas que querem comer bem em casa")
4. **O que te diferencia?** (ex.: "monto o cardápio com o que a pessoa já tem")
5. **O que não pode faltar quando eu trabalhar para você?** (ex.: "falar de um jeito simples, sem frescura")
6. **O que nunca pode entrar aqui?** Não pergunte no vazio: **mostre a lista pronta abaixo** e peça para ela tirar ou acrescentar.

Lista pronta da pergunta 6 (sempre presente, mesmo que ela não diga nada):
- senhas, números de documento e de cartão;
- nome completo, endereço, telefone e e-mail de clientes;
- saúde, alergias e restrições alimentares de pessoas identificadas;
- extratos, valores recebidos e dados bancários;
- documentos pessoais e de família;
- fotos de pessoas e de casas de clientes.
Pergunte também: "tem algum material seu que é segredo de método e não deve entrar?".

**Ao fim de cada resposta**, anote no `instalacao-andamento.md`. **Ao fim da pergunta 6**, mostre e salve `contexto/fronteira.md`. Todas as skills consultam esse arquivo antes de guardar ou ler qualquer coisa.

Regra que vale daqui em diante: **cliente entra só como perfil** ("mulheres ocupadas de 35 a 50 anos"), nunca com nome, contato ou dado pessoal, a menos que a fronteira diga o contrário.

## Etapa 2: o jeito dela de falar

Explique em uma frase: "é daqui que eu aprendo como você fala de verdade; a entrevista sozinha dá uma voz genérica". Ofereça, nesta ordem:

1. **Falar:** peça que ela use o ditado que já usa no computador e conte, falando, como explicaria o trabalho dela para uma cliente nova. Pode mandar em várias mensagens. Fala transcrita mostra a voz melhor que texto escrito.
2. **Textos dela:** 3 a 5 legendas, um e-mail, uma receita escrita por ela, um texto do site.
3. **Mensagens dela para clientes:** se quiser, ela **copia e cola só as mensagens que ela mesma escreveu**, apagando nomes e telefones antes. Não peça a conversa inteira nem o arquivo exportado do WhatsApp: as falas das clientes não devem entrar.

Com o material, escreva `contexto/voz.md`:
- como ela abre e fecha mensagens;
- palavras e expressões que ela usa;
- tamanho das frases, tom (calor, formalidade, humor);
- se usa emoji, travessão, abreviações, e como. Fala ditada não mostra isso: **pergunte direto** ("nas suas legendas e mensagens, você usa emoji? quais? abrevia palavras?") e registre a resposta;
- **o que ela nunca diria** (a régua dela): comece com o que o material mostra e acrescente o que ela disser.

Se ela não tiver material agora, escreva pela entrevista e marque no topo: "provisória, falta amostra real". Mostre e salve.

## Etapa 3: o mapa das pastas que ela já tem

O segundo cérebro precisa saber onde as coisas dela moram, sem copiar nada.

1. Pergunte onde fica a pasta principal de trabalho (no Drive ou no computador).
2. Liste **só as pastas de primeiro nível**, sem entrar em nenhuma.
3. Com a fronteira na mão, marque com ela quais pastas **ficam fora** (clientes, financeiro, saúde, documentos pessoais, o que a fronteira disser). **Pastas de fotos e vídeos ficam fora por padrão.** Dessas, registre só que existem. Não abra, não liste o conteúdo. Anote a lista no `instalacao-andamento.md` assim que ela confirmar.
4. Só nas pastas liberadas, liste os nomes dos arquivos. Em pasta grande (mais de 50 itens), conte e mostre só 10 nomes de exemplo. Se um nome de arquivo trouxer nome de pessoa, não cite no chat nem copie para o mapa.
5. Em cada pasta marcada como "consulta", **abra um arquivo de amostra**. Arquivos nativos do Google (Documentos, Planilhas: aparecem como `.gdoc`, `.gsheet`) são só atalhos e não podem ser lidos. Se for o caso, avise e combine com ela: baixar os mais usados como Word ou PDF numa subpasta, ou colar o texto na conversa quando precisar. Registre o combinado no mapa.
6. Monte `contexto/mapa-das-areas.md`. Na coluna "O que tem", descreva o tipo de conteúdo, **nunca nome de cliente**:

```
| Área | Onde está | O que tem | Como o cérebro usa |
|---|---|---|---|
| Receitas | G:\Meu Drive\Receitas | cerca de 40 receitas, por tipo de prato | consulta quando ela pedir |
| Financeiro | G:\Meu Drive\Financeiro | (não aberta) | fica fora |
```

"Como o cérebro usa" tem três valores: **consulta quando ela pedir** · **lê para se orientar** · **fica fora**.

7. Aponte o que viu, uma linha cada: arquivo que parece duplicado, pasta com nome confuso, coisa importante sem pasta. **Só aponte.**
8. No `CLAUDE.md` da raiz, na seção "Minhas áreas de trabalho", escreva: "ver `contexto/mapa-das-areas.md`".

## Etapa 4: os documentos de contexto

Proponha, numa única tela, os documentos que ainda faltam e que couberem:

| Arquivo | Quando escrever |
|---|---|
| `sobre-mim.md` | sempre |
| `produtos.md` | se ela vende ou entrega algo |
| `publico.md` | se ela falou de quem compra (só perfil, nunca nomes) |
| `metodo.md` | se ela descreveu um jeito próprio de trabalhar |
| `rotina.md` | se ela falou da rotina e das ferramentas |

(`fronteira.md`, `voz.md` e `mapa-das-areas.md` já foram salvos nas etapas anteriores.)

Escreva em primeira pessoa, com as frases dela. Ajuste o que ela pedir e salve.

## Etapa 5: o primeiro hábito

A instalação só termina quando ela escolhe **um gesto** que vai repetir. Ofereça exemplos ligados ao trabalho dela e deixe ela escolher:
- "no fim do dia eu falo o que aconteceu e digo salva a sessão";
- "toda receita ou ideia boa que eu achar, eu jogo aqui";
- "toda conversa importante com cliente, eu resumo aqui, sem dados dela".

Grave o gesto no `CLAUDE.md` da raiz, na seção "Meu hábito", com a data.

## Etapa 5b: ajustar as skills ao jeito dela

As skills desta casa são iguais para todo mundo. O que é só dela fica em `contexto/ajustes-das-skills.md`, que as skills leem antes de trabalhar. Nunca edite os arquivos `SKILL.md` para isso.

Proponha e escreva:

```
# Ajustes das skills · [data]

## escrever-como-eu
- Formatos que ela mais usa: [ex.: legenda de receita, mensagem para cliente]
- Formato próprio dela que não está na skill: [ex.: cardápio da semana] e como ela faz
- Como ela pede texto: [ex.: "faz um textinho"]

## segundo-cerebro
- Assuntos que vão se repetir (viram páginas em temas/): [ex.: pratos, fornecedores, eventos]
- Áreas do mapa que as skills podem consultar: [lista]
- Como ela chama as coisas: [ex.: "minhas fixas" = clientes do pacote trimestral]

## o que ela quer automatizar depois
- [tarefas que ela repete e podem virar skill]
```

Mostre, ajuste com ela e salve.

## Etapa 6: o raio-X final

Primeiro, apague `contexto/instalacao-andamento.md` (a instalação está completa). Depois, feche com um resumo curto no chat:

```
Seu segundo cérebro está pronto.

O que eu já sei de você: [3 linhas]
Onde estão suas coisas: [n] áreas mapeadas, [n] ficam fora
O que nunca entra: [lista curta]
Seu hábito desta semana: [o gesto]

Frases para usar a partir de agora:
• "salva isso no meu segundo cérebro"
• "o que eu sei sobre [assunto]?"
• "escreve [um post / uma legenda / uma mensagem] sobre [assunto]"
• "salva a sessão", no fim de um dia de trabalho
• "transforma isso numa skill", quando repetir a mesma tarefa
```

Depois, repita **como abrir o Claude Code direto nesta pasta**, do jeito que ela usa (anotado na Etapa 0), com o caminho completo preenchido:
- pelo aplicativo do Claude (aba Code): escolher a pasta `[caminho]` ao abrir;
- pelo terminal: abrir o terminal e digitar `cd "[caminho]"` e depois `claude`.
Lembre a regra de ouro: toda conversa de trabalho começa nesta pasta.


## Não faz

- Não move, renomeia nem apaga arquivos dela.
- Não abre nem lista o que está na fronteira.
- Não guarda dado pessoal de cliente.
- Não conecta serviços externos, não cria agente, não instala nada além desta pasta.
