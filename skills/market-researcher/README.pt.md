# Market Researcher

**Idioma:** [Português (Brasil)](./README.pt.md) | [English](./README.md) | [Tiếng Việt](./README.vi.md) | [中文](./README.zh.md)

Tome uma decisão de mercado com pesquisa documental atual e com citações, não com uma resposta de chatbot impossível de conferir.

## Instalação

```bash
npx skills add tronghieu/agent-skills --skill market-researcher
```

Experimente:

```text
/market-researcher Vale a pena levar adiante um serviço de kits de refeição por assinatura para quem come sozinho na Alemanha? Faça uma análise rápida.
```

```text
/market-researcher Estime o TAM, o SAM e o SOM do ano 3 para software B2B de gestão de despesas no Sudeste Asiático.
```

```text
/market-researcher Quais são os concorrentes diretos, os substitutos e o status quo para um SaaS de contabilidade voltado a empresas de médio porte no Canadá?
```

```text
/market-researcher Análise aprofundada: que regulação, comportamento de pagamento e tendências podem viabilizar ou inviabilizar um negócio de recarga de veículos elétricos no Vietnã?
```

Diferente da resposta de um chatbot comum, as afirmações factuais ficam ligadas a uma fonte registrada, as estimativas mostram os dados de entrada e a fórmula, e os conflitos ou premissas sem solução continuam visíveis.

## Para quem é

Use quando um fundador, time de produto ou de crescimento, estrategista, consultor, líder de desenvolvimento de negócios ou analista precisa de evidência para uma decisão de mercado. As decisões típicas incluem se é o caso de construir, lançar, entrar em um mercado, definir preço, posicionar ou investigar mais.

A pesquisa pode se concentrar em uma ou mais áreas:

- definição de mercado, TAM/SAM/SOM e faixas de crescimento;
- concorrentes diretos, indiretos, substitutos e o status quo;
- sinais públicos de demanda e de disposição a pagar; ou
- tendências, tecnologia e regulação relevantes para a decisão.

## Como a pesquisa mantém o rigor

Primeiro, o agente confirma a decisão, o cliente-alvo, a geografia e as restrições. Depois pesquisa evidências atuais na web e as que o usuário fornece, registra cada fonte com datas e um grau de confiança e distingue fatos com fonte de premissas.

O dimensionamento parte de uma definição explícita de mercado e de métodos que podem ser conferidos, como número de compradores × preço. A análise rápida usa um método e uma checagem de plausibilidade e entrega uma faixa ampla; a análise aprofundada usa pelo menos dois métodos independentes. Divergências relevantes são explicadas (por exemplo, ano, definição, moeda ou medida de receita diferentes, ou uso de GMV), em vez de sumirem em uma média.

O trabalho sobre concorrentes mapeia as alternativas que o comprador pode de fato escolher, inclusive não fazer nada. O trabalho sobre demanda busca sinais em avaliações públicas, comunidades, anúncios de vagas e preços; ele separa reclamações frequentes da evidência de que as pessoas gastam dinheiro com uma solução improvisada. O trabalho sobre macroambiente e tendências se concentra nos poucos fatores que poderiam mudar esta oportunidade e diz o que cada um implica para a decisão.

Antes da entrega, uma revisão cética confere de novo as afirmações que mais pesam na decisão, as contas, as datas e a concentração de fontes. A incerteza que resta vira uma ressalva, não uma lacuna escondida.

## O que esperar

Comece pela decisão que você precisa tomar. Se souber, inclua o produto ou serviço, o comprador, a geografia, o horizonte de tempo, as restrições e a evidência que mudaria a sua opinião. O agente usa por padrão o modo Quick Scan (análise rápida) e confirma o recorte da pesquisa antes de seguir.

| Modo | Melhor para | Escopo |
| --- | --- | --- |
| **Quick Scan** (padrão) | “Vale a pena olhar isto mais de perto?” | Resumo de seguir ou não seguir, feito em uma sessão: um método de dimensionamento com checagem, 5–10 concorrentes, os principais sinais de demanda e 2–3 ventos a favor ou fatores que matam a ideia. |
| **Deep Dive** (análise aprofundada) | “Em que exatamente estamos entrando?” | Um relatório que pode ser retomado, só com as frentes que você escolher: dimensionamento, concorrentes, demanda e/ou macroambiente. |

Você recebe uma recomendação com o nível de confiança declarado, os fatos que a sustentam, a ressalva mais importante e as perguntas em aberto para pesquisa primária. O material de apoio inclui o registro de fontes, achados rastreáveis, dados de entrada e premissas dos cálculos e o relatório.

Na frente de demanda, toda persona é explicitamente uma **hipótese a validar**, nunca um fato sobre o cliente. Cada uma está ligada à evidência disponível ou marcada como premissa e traz uma forma de testá-la.

Quando o agente consegue delegar trabalho, as frentes de pesquisa podem correr em paralelo, com faixas separadas de identificadores de fonte; caso contrário, correm em sequência. Nos dois casos, a síntese e a verificação finais aplicam as mesmas regras de citação.

## Combine com outras skills

- Use o [Design Thinking](../design-thinking/README.md) (em inglês) depois desta pesquisa quando precisar de entrevistas, testes ou protótipos para validar hipóteses de demanda e a disposição a pagar, que a evidência pública não consegue provar.
- Use o [Strategy Board](../strategy-board/README.pt.md) quando precisar pesar esta evidência de mercado junto com as capacidades da empresa, os trade-offs e as opções estratégicas.
- Use o [Critical Thinking](../critical-thinking/README.md) (em inglês) quando a recomendação envolver muito risco e você quiser testar sob pressão as premissas, o raciocínio e os limites da evidência.

## Limites

Esta é uma pesquisa documental: depende de fontes acessíveis na web e dos documentos que você fornece. Não substitui entrevistas com clientes, questionários, observação de comportamento nem orientação financeira e jurídica. Sinais públicos podem sugerir necessidades e disposição a pagar, mas não conseguem estabelecer o que um cliente específico vai comprar. Se a pesquisa atual na web não estiver disponível, a skill deve dizer isso, em vez de trocar evidência por memória.
