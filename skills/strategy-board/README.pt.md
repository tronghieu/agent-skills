# Strategy Board

**Idioma:** [Português (Brasil)](./README.pt.md) | [English](./README.md) | [Tiếng Việt](./README.vi.md) | [中文](./README.zh.md)

Transforme uma pergunta de negócio decisiva em uma recomendação com fontes, testada sob pressão, que dá ao executivo uma escolha de verdade.

## Instalação

```bash
npx skills add tronghieu/agent-skills --skill strategy-board
```

## Comece por uma decisão

Use `/strategy-board` em linguagem comum. Por exemplo:

```text
/strategy-board Devemos entrar na Indonésia no ano que vem? Se sim, por qual segmento?
/strategy-board Compare desenvolver, comprar ou firmar parceria para o nosso sistema de gestão de armazéns.
/strategy-board Teste sob pressão a aquisição que propomos antes de pedirmos a aprovação do conselho.
/strategy-board Precisamos de um plano anual que realoque recursos em todo o nosso portfólio de produtos.
```

## Por que usar um conselho em vez de um chatbot comum?

Uma conversa comum pode dar uma resposta plausível em uma única passada. O Strategy Board foi desenhado para tornar a decisão mais defensável:

- Monta uma base de fatos antes de concluir; os números têm fonte ou aparecem explicitamente como premissas.
- Compara pelo menos três opções reais e bem diferentes entre si, não uma resposta preferida com duas opções de fachada.
- Separa os raciocínios de mercado, inovação, finanças, execução, incerteza e risco, para que o otimismo em uma área não esconda a fraqueza de outra.
- Submete a direção escolhida a um time adversário (red team) antes da recomendação, registra os riscos que permanecem e deixa visíveis os trade-offs, inclusive o que não fazer.

## Para quem é

Use quando um fundador, executivo, líder de unidade de negócio, líder de estratégia ou consultor é o responsável por uma escolha de alto impacto: entrada em mercado, investimento, desenvolver ou comprar, preço, prioridade de portfólio, transformação, resposta a concorrente, recuperação de um negócio em crise, fusões e aquisições ou plano anual. Uma análise pontual, como um pre-mortem ou o dimensionamento de uma oportunidade, também pode usar só o especialista indicado, sem o processo completo.

## Como o trabalho acontece

O sócio-diretor primeiro confirma a decisão real, o escopo, os critérios de sucesso, as restrições, o apetite a risco e o ambiente estratégico. Depois, o processo completo passa por pontos de revisão visíveis:

1. **Briefing:** enquadra a decisão e confirma a pergunta com o executivo.
2. **Base de fatos:** reúne evidência pública e os fatos internos que você fornece; registra as lacunas como premissas nomeadas.
3. **Análise dirigida:** usa só as lentes de que a pergunta precisa.
4. **Opções:** compara três direções defensáveis pelos mesmos critérios; o executivo escolhe uma direção.
5. **Teste sob pressão:** testa caminhos de falha, cenários, evidências e dependências de execução antes da recomendação.
6. **Recomendação:** apresenta uma argumentação pronta para o conselho, que começa pela resposta e inclui opções rejeitadas, riscos aceitos e renúncias explícitas; o executivo aprova ou revisa.
7. **Roteiro de execução:** traduz a escolha aprovada em responsáveis, ações de 90 dias, métricas de entrega, realocação de recursos, sinais a acompanhar e gatilhos de revisão.

O conselho faz uma pausa nas etapas de briefing, opções e recomendação. Você pode refinar, aprofundar, contestar uma análise ou seguir em frente; informação interna que falta continua sendo premissa, em vez de virar certeza inventada.

## O que você fornece

Traga a decisão e o prazo, o resultado desejado, o escopo, as restrições inegociáveis, a tolerância a risco, as partes interessadas, os números e as capacidades internas relevantes, o que já foi tentado e a evidência que poderia mudar a sua opinião. O conselho pesquisa fontes públicas, mas não tem como conhecer a sua realidade interna se você não a informar.

## O que você recebe

- Um briefing de decisão confirmado e um registro de evidências e premissas
- As análises de especialistas relevantes, com o que elas implicam para a decisão
- Uma comparação das opções estratégicas pelos mesmos critérios
- Um pre-mortem ou teste de cenários, com sinais de alerta e medidas de mitigação
- Uma recomendação pronta para o conselho, o registro da decisão e, depois da aprovação, um roteiro de execução

Em uma análise pontual, o resultado principal é um memorando autossuficiente; o material de apoio fica disponível como apêndice, não como leitura obrigatória.

## O conselho e a deliberação na Boardroom

**Drucker** conduz o trabalho e questiona o enquadramento. Os especialistas representam responsabilidades distintas: **Porter** (mercados e concorrência), **Christensen** (inovação e as tarefas que o cliente quer realizar), **Graham** (valor e impacto financeiro do cenário desfavorável), **Grove** (capacidades e execução), **Wack** (cenários e incerteza), **Taleb** (risco, no papel de time adversário) e **Minto** (síntese com a resposta primeiro).

Para uma escolha realmente disputada, você pode convocar uma sessão da Boardroom. Três ou quatro membros relevantes dão primeiro posições independentes, possivelmente em frentes de trabalho paralelas e separadas, antes de ver a opinião uns dos outros. Em seguida, você acompanha os pontos de acordo, a divergência real, uma rodada curta de perguntas cruzadas e o registro das discordâncias; essa sequência reduz o pensamento de grupo e expõe a premissa ou o trade-off que de fato precisa do seu julgamento. O conselho recomenda e registra. Quem ocupa a cadeira do executivo continua sendo você.

## Skills complementares

- **Precisa de muita evidência externa?** Use o [Market Researcher](../market-researcher/README.md) (em inglês) antes do conselho ou em paralelo para dimensionamento de mercado, mapeamento de concorrentes, sinais de demanda e pesquisa macro com citações; os achados com fonte podem alimentar a base de fatos.
- **Precisa apresentar ao vivo o argumento aprovado?** Use o [SlideWright](../slidewright/README.md) (em inglês) depois da recomendação para montar uma apresentação web conduzida pelo apresentador. O Strategy Board fornece o argumento e os números com fonte; o SlideWright transforma esse material nos recursos visuais da apresentação.

## Limites

O Strategy Board é consultivo: não decide, não aprova investimentos, não substitui o julgamento do executivo e não fabrica fatos. Evidência pública não valida a capacidade interna nem o que cada cliente vai comprar. Decisões importantes ainda precisam da devida revisão financeira, jurídica, operacional e de especialistas da área. O método torna explícitos a incerteza, a divergência e o risco que resta; não consegue eliminá-los.
