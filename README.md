# O Segundo Cérebro · Código Raiz

Uma pasta sua, no seu computador, que faz a IA abrir a conversa já sabendo quem você é e onde estão as suas coisas.

## Como instalar

Você precisa do **Claude Code** no computador (pelo aplicativo do Claude, na aba **Code**, ou pelo terminal). Não serve o chat comum do Claude: ele não enxerga as pastas do computador.

1. Abra o Claude Code em qualquer pasta.
2. Cole esta frase:

```
Quero instalar o meu segundo cérebro. Faça assim, me explicando cada passo em linguagem simples: 1) confira se o Git está instalado; se não estiver, me diga como instalar e pare. 2) Procure a pasta do meu Google Drive no computador (Meu Drive ou My Drive, no disco G: ou dentro da minha pasta de usuário). Se não achar, use a pasta Documentos. Me mostre o caminho escolhido e espere eu confirmar. 3) Se já existir uma pasta segundo-cerebro nesse lugar, me avise e não baixe nada. Se não existir, baixe https://github.com/clara968/segundocerebro com git clone --depth 1 para uma pasta chamada segundo-cerebro nesse lugar, e depois apague a pasta oculta .git que vem junto. 4) Trabalhando dentro da pasta segundo-cerebro, leia o CLAUDE.md e siga a skill que está em .claude/skills/instalar/SKILL.md, desde o começo.
```

3. A partir daí é conversa: uma entrevista curta, o seu jeito de falar, e o mapa das pastas que você já usa. Leva perto de uma hora; se precisar parar, é só voltar depois e dizer **continua a instalação**.
4. No fim, você recebe um raio-X do que ficou pronto e aprende a abrir o Claude Code direto na pasta do seu segundo cérebro. A partir daí, é sempre por lá.

## O que vem dentro

```
segundo-cerebro/
├── CLAUDE.md                    O mapa da casa: o que a IA lê primeiro, toda sessão
├── contexto/                    Onde os seus documentos nascem (sobre você, sua voz...)
└── .claude/skills/
    ├── instalar/                A entrevista, o mapa das suas pastas e o primeiro hábito
    ├── segundo-cerebro/         Guarda, consulta, faz faxina e salva a sessão
    └── escrever-como-eu/        Escreve no seu tom e aprende com cada correção
```

## O que você diz no dia a dia

| Você diz | Acontece |
|---|---|
| "salva isso no meu segundo cérebro" | guarda a decisão, ideia ou fonte no lugar certo |
| "o que eu sei sobre X?" | consulta o acervo e responde citando as páginas |
| "escreve um post sobre X" | escreve no seu tom; cada correção sua vira regra |
| "faz uma faxina" | acha duplicatas, contradições e coisa velha, e propõe a arrumação |
| "salva a sessão" | registra o que foi decidido e o que ficou pendente |
| "transforma isso numa skill" | vira habilidade nova o que você repetiu algumas vezes |

## Para ver o seu cérebro desenhado

Depois de umas duas semanas de uso, você pode abrir a pasta `segundo-cerebro` no **Obsidian** (gratuito) para ler e navegar pelas páginas e ver como elas se ligam. É opcional e não muda nada para o Claude.

**Clara Hollanda · Código Raiz**
