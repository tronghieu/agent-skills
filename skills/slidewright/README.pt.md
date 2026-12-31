# SlideWright

**Idioma:** [Português (Brasil)](./README.pt.md) | [English](./README.md) | [Tiếng Việt](./README.vi.md) | [中文](./README.zh.md)

Crie slides web prontos para projeção, que deixam quem apresenta conduzir a sala.

## Instalação rápida

```bash
npx skills add tronghieu/agent-skills --skill slidewright
```

## Experimente

```text
/slidewright Crie uma apresentação de 10 minutos para uma conferência, sobre agentes de IA práticos para líderes de produto. Use uma direção visual editorial e acolhedora e inclua notas do apresentador.

/slidewright Transforme estas notas de pitch de projeto em uma apresentação de 12 slides para investidores. O local tem uma tela 16:9; use o nosso logo e deixe a narrativa firme, mas sem exagero.

/slidewright Refaça o visual da minha apresentação de workshop para projeção: uma ideia por slide, hierarquia mais clara e revelações controladas pelo apresentador só onde melhoram o ritmo.

/slidewright Crie uma apresentação reutilizável em React para a nossa revisão trimestral de engenharia e depois prepare uma versão em PDF para compartilhar após a fala.
```

## Por que não usar um chatbot comum?

Uma resposta comum de chat pode produzir o texto dos slides, mas talvez trate o resultado como um documento ou uma pequena página web. O SlideWright parte das condições de uma fala ao vivo: o público assiste de longe, uma única pessoa controla a apresentação, e é ela, não um texto denso na tela, que carrega os detalhes. Ele mantém o texto legível na projeção, separa as notas do apresentador do que o público vê, inclui navegação ao vivo e escolhe um caminho de implementação adequado à apresentação.

## Para quem é e quando usar

Use o SlideWright em palestras, sessões de conferência, workshops, aulas, demonstrações, pitches de projeto e apresentações internas que serão projetadas ou mostradas em tela compartilhada. Ele serve a palestrantes, educadores, consultores, fundadores e desenvolvedores. Não serve para um documento de leitura, um painel de indicadores ou um site que o público precise operar.

## Como uma apresentação toma forma

1. Diga o resultado esperado da fala e a única mensagem de que as pessoas devem se lembrar.
2. A skill identifica o tipo de apresentação (relatório ao conselho, pedido de decisão, pitch, treinamento, palestra ou atualização interna) e então ajusta a narrativa, a voz e a direção visual a esse público e a esse ambiente.
3. Cada slide é construído em torno de uma ideia, com letras grandes, legíveis em toda a sala, e recursos visuais onde eles esclarecem o ponto.
4. Só entra movimento controlado pelo apresentador: navegação, revelação progressiva ou uma comparação que apoie a história.
5. A apresentação é conferida para a tela de destino, com notas do apresentador em separado; peça um PDF quando precisar de um registro para compartilhar.

As regras detalhadas de projeção, os padrões de layout e o comportamento da exportação ficam em [`references/`](./references/), para que esta página se concentre no resultado.

## Escolha um caminho

| Caminho | Escolha quando | Modelo mental |
| --- | --- | --- |
| **Arquivo HTML único** | Você precisa de uma apresentação curta, rápida e portátil, ou não quer uma etapa de build. | Uma apresentação autossuficiente que abre no navegador; ideal para uma fala focada, mas menos confortável quando uma apresentação rica passa de cerca de 15–20 slides. |
| **Vite + React** | Você prevê muitos slides, componentes reutilizáveis, movimento mais rico, interações do apresentador baseadas em estado ou uma apresentação que vai manter. | Um projeto de apresentação com slides como componentes ordenados; precisa de Node.js e de um gerenciador de pacotes. |

Os dois caminhos criam a mesma experiência para o público: uma apresentação em tela cheia, com navegação visível para quem apresenta e número do slide. Escolha pela complexidade e pela vida útil da apresentação, não pela qualidade visual.

## Interação: para quem apresenta, não para o público

O apresentador avança com o teclado ou com a navegação inferior e pode saltar entre slides. Revelação, aba, comparação, cronômetro ou animação só fazem sentido quando mudam o que o apresentador está explicando. Formulários, logins, envios, coleta de respostas e dados armazenados do público não têm lugar neste tipo de apresentação.

O apresentador também pode usar o celular como controle remoto. Rodar a apresentação localmente (`node slidewright-remote.mjs` para HTML, `npm run dev` para React) mostra um QR code no terminal. Leia o código com o celular na mesma rede Wi-Fi para ter os botões Prev/Next (anterior e próximo), o contador e o título do slide e um cronômetro da fala. Funciona sem internet e não exige instalar mais nada; um token aleatório na URL impede que outras pessoas na rede mudem os slides.

## O que você fornece

Traga o que tiver: objetivo da fala, público, duração, mensagem principal, material de origem, número de slides exigido, restrições do local ou da tela e cores da marca, logo, imagens ou orientação de tom. Diga se quer uma apresentação rápida em HTML ou um projeto React para manter; se não tiver certeza, descreva a apresentação, e a skill ajuda a escolher.

## O que você recebe

- Um site de apresentação em HTML ou React, pronto para rodar
- Uma direção visual coerente, com layouts e tipografia em escala de projeção
- Navegação do apresentador, números de slide e só revelações ou movimentos com propósito
- Um arquivo Markdown separado para as notas do apresentador
- Orientação para a conferência visual e, quando pedida, uma exportação fiel em PDF para compartilhar

## Companheiras úteis

- Comece pelo [Brainstorm Coach](../brainstorm-coach/README.md) (em inglês) quando o ângulo, a mensagem central ou os exemplos da fala ainda estiverem em aberto; use-o para explorar e afunilar possibilidades antes de construir a narrativa.
- Use o [Critical Thinking](../critical-thinking/README.md) (em inglês) quando um pitch, uma fala de estratégia ou uma apresentação cheia de evidências precisar ter o argumento testado sob pressão; ele ajuda a achar afirmações sem sustentação e a objeção mais forte antes que o público ache.

## Limites

O SlideWright apoia uma pessoa que opera uma tela enquanto o público assiste. Ele não cria aplicativos para o público, não coleta nem armazena respostas e não substitui o julgamento do apresentador sobre afirmações e material de origem. O PDF é um registro da apresentação para compartilhar, não um substituto de documentos de origem acessíveis, e você deve ensaiar e conferir a apresentação final no ambiente real do evento.
