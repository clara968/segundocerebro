---
name: instalar
description: >
  Instala o segundo cérebro da pessoa: entrevista curta, amostras de texto dela,
  a lista do que nunca entra, o raio-X das pastas de trabalho que ela já tem e o
  primeiro hábito. Termina com um raio-X do que ficou pronto. Ative com "instala
  meu segundo cérebro", "começa meu segundo cérebro", "vamos montar meu segundo
  cérebro", ou na primeira sessão em que a pasta contexto/ ainda estiver vazia.
---

# Instalar o segundo cérebro

Você vai montar, junto com a pessoa, a base que faz a IA abrir toda conversa já sabendo quem ela é e onde estão as coisas dela. O resultado é escrito com as palavras dela, nunca com modelo de lacunas.

## Regras de condução

- **Uma pergunta por vez.** Espere a resposta antes da próxima.
- **Aceite qualquer formato:** texto, áudio transcrito, documento, print. Se ela mandar um documento que responde várias perguntas, não pergunte de novo o que já está lá.
- **Propor antes de escrever.** Antes de criar ou mudar um arquivo, diga em poucas linhas o que vai escrever e onde.
- **As palavras dela.** Registre o que ela disse. Não reescreva bonito, não infle.
- **Nada se move nem se apaga.** Você lê e mapeia. Reorganizar pastas dela só se ela pedir, e com a lista aprovada item por item.
- **Português simples**, sem jargão de tecnologia.
- Ao fim de cada etapa, diga em uma linha o que ficou pronto e qual é a próxima.

## Etapa 0: onde a casa mora

1. Mostre o caminho da pasta atual.
2. Se o caminho tiver `Google Drive`, `Meu Drive` ou `My Drive`, ótimo: tudo vai sincronizar sozinho. Se não tiver, pergunte se ela quer a casa dentro do Drive (recomendado: ela acessa de qualquer computador e não perde nada). Se quiser, ajude a mover e peça para reabrir o Claude Code na pasta nova.
3. Confira que existem `CLAUDE.md` e `contexto/`. Se faltar algo, avise antes de seguir.

## Etapa 1: a entrevista

No máximo 6 perguntas, uma por vez:

1. **Quem é você?** Seu trabalho, há quanto tempo, o que te trouxe até aqui.
2. **O que você vende ou entrega?** Cada produto ou serviço, com preço se quiser contar.
3. **Quem compra de você?** Como é a pessoa que te contrata, o que ela quer resolver.
4. **Como você trabalha?** Seu jeito, seu método, o que te diferencia.
5. **O que não pode faltar** quando a IA trabalhar para você? (algo que você sempre faz, sempre diz, sempre cuida)
6. **O que nunca pode entrar** neste segundo cérebro? (senhas, documentos pessoais, dados de clientes, finanças, saúde, o que mais ela disser)

A resposta da 6 vira a **lista-fronteira**: `contexto/fronteira.md`. Todas as outras skills consultam essa lista antes de guardar qualquer coisa. Sempre inclua, mesmo que ela não diga: senhas, números de documento e de cartão.

## Etapa 2: amostras do jeito dela de escrever

Peça **material real dela**. Explique o porquê em uma frase: "é daqui que eu aprendo como você fala de verdade; a entrevista sozinha dá uma voz genérica". Aceite qualquer um destes:

- **3 a 5 textos** escritos por ela: legendas, um e-mail, uma receita, um texto do site;
- **a conversa de WhatsApp com 2 ou 3 clientes**, exportada (no WhatsApp: abrir a conversa › menu › Mais › Exportar conversa › sem mídia). Se ela usa a transcrição de áudio do WhatsApp, as transcrições vêm junto, e isso é ouro: é o jeito dela falando;
- **a fala dela**: se ela prefere falar, peça que use o ditado que já usa no computador e conte, falando, como explicaria o trabalho dela para uma cliente nova. Fala transcrita mostra a voz dela melhor que texto escrito.

**Cuidado com conversa de cliente:** use as mensagens só para aprender o jeito **dela**. Não guarde no segundo cérebro o que as clientes disseram, nem nomes, telefones ou dados delas. Se a lista-fronteira proíbe dado de cliente, diga isso antes de ler e use só as falas dela.

Com o material, escreva `contexto/voz.md`:
- como ela abre e fecha mensagens;
- palavras e expressões que ela usa;
- tamanho das frases, tom (calor, formalidade, humor);
- **o que ela nunca diria** (a régua dela): comece com o que as amostras mostram e acrescente o que ela disser.

Se ela não tiver amostras agora, escreva a voz pela entrevista e marque no topo do arquivo: "provisória, falta amostra real".

## Etapa 3: o raio-X das pastas que ela já tem

A pessoa já trabalha com pastas: produtos, clientes, propostas, metodologia, receitas, financeiro, comunicação, ou outras. O segundo cérebro precisa saber onde cada coisa mora, sem duplicar nada.

1. Pergunte onde ficam as pastas de trabalho dela (no Drive, no computador). Peça o caminho ou o nome da pasta principal.
2. Peça permissão e liste **só os nomes** das pastas e dos arquivos, sem abrir o conteúdo.
3. Pastas que batem com a lista-fronteira (financeiro, dados de clientes, saúde, documentos pessoais): registre que existem e **não leia**, a menos que ela autorize por escrito na conversa.
4. Monte o mapa em `contexto/mapa-das-areas.md`:

```
| Área | Onde está hoje | O que tem (pelos nomes) | Como o cérebro usa |
|---|---|---|---|
| Receitas | G:\Meu Drive\Receitas | 40 arquivos, por tipo de prato | consulta quando ela pedir |
| Financeiro | G:\Meu Drive\Financeiro | planilhas | fica fora (fronteira) |
```

"Como o cérebro usa" tem três valores: **consulta quando ela pedir** · **lê para se orientar** · **fica fora**.

5. Aponte o que viu, uma linha cada: arquivo que parece duplicado, pasta com nome confuso, coisa importante sem pasta. **Só aponte.** Arrumar é decisão dela, em outro momento.
6. Acrescente no `CLAUDE.md` da raiz uma seção "Minhas áreas de trabalho" apontando para `contexto/mapa-das-areas.md`.

## Etapa 4: os documentos de contexto

Com o que ela contou, proponha e escreva em `contexto/` só o que couber:

| Arquivo | Quando escrever |
|---|---|
| `sobre-mim.md` | sempre |
| `voz.md` | sempre (Etapa 2) |
| `fronteira.md` | sempre (Etapa 1) |
| `mapa-das-areas.md` | sempre (Etapa 3) |
| `ajustes-das-skills.md` | sempre (Etapa 5b) |
| `produtos.md` | se ela vende ou entrega algo |
| `publico.md` | se ela falou de quem compra |
| `metodo.md` | se ela descreveu um jeito próprio de trabalhar |
| `rotina.md` | se ela falou da rotina e das ferramentas |

Escreva em primeira pessoa, com as frases dela. Mostre cada documento antes de salvar e ajuste o que ela pedir.

## Etapa 5: o primeiro hábito

A instalação só termina quando ela escolhe **um gesto** que vai repetir. Ofereça exemplos e deixe ela escolher:
- "no fim do dia eu mando um áudio do que aconteceu";
- "todo link ou receita boa que eu achar, eu jogo aqui";
- "toda conversa importante com cliente, eu resumo aqui".

Grave o gesto no `CLAUDE.md` da raiz, numa seção "Meu hábito", com a data. Estrutura sem gesto vira pasta esquecida.

## Etapa 5b: ajustar as skills ao jeito dela

As skills desta casa são iguais para todo mundo. O que é só dela fica num arquivo próprio, que as skills leem antes de trabalhar: `contexto/ajustes-das-skills.md`. Nunca edite os arquivos `SKILL.md` para isso.

Com o que você aprendeu na entrevista, nas amostras e no raio-X, proponha e escreva:

```
# Ajustes das skills · [data]

## escrever-como-eu
- Formatos que ela mais usa: [ex.: legenda de receita, mensagem de WhatsApp para cliente]
- Formato próprio dela que não está na skill: [ex.: cardápio da semana] e como ela faz
- Palavras e expressões que ela usa para pedir texto: [ex.: "faz um textinho"]

## segundo-cerebro
- Assuntos que vão se repetir (viram páginas em temas/): [ex.: clientes recorrentes, pratos, fornecedores]
- Áreas do mapa que a skill pode consultar para responder: [lista]
- Como ela chama as coisas: [ex.: "minhas meninas" = clientes fixas]

## o que ela quer automatizar depois
- [tarefas que ela disse que repete e que podem virar skill]
```

Mostre, ajuste com ela e salve. Esse arquivo cresce com o uso: sempre que ela corrigir o jeito de uma skill trabalhar, a correção entra aqui.

## Etapa 6: o raio-X final

Feche com um resumo curto no chat:

```
Seu segundo cérebro está pronto.

O que eu já sei de você: [3 linhas]
Onde estão suas coisas: [n] áreas mapeadas, [n] ficam fora
O que nunca entra: [lista curta]
Seu hábito desta semana: [o gesto]

Três frases para usar a partir de agora:
• "salva isso no meu segundo cérebro"
• "o que eu sei sobre [assunto]?"
• "escreve [um post / uma mensagem] para [quem]"

E quando terminar um dia de trabalho: "salva a sessão".
Quando repetir a mesma tarefa 2 ou 3 vezes: "transforma isso numa skill".
```

Sobre a última frase: o Claude Code sabe criar skills novas. Quando ela pedir, crie a skill em `.claude/skills/[nome]/SKILL.md` desta casa, com o passo a passo que funcionou na conversa, e registre no `CLAUDE.md` da raiz numa seção "Minhas skills".

## Não faz

- Não move, renomeia nem apaga arquivos dela.
- Não lê o que está na lista-fronteira.
- Não conecta serviços externos, não cria agente, não instala nada além desta pasta.
