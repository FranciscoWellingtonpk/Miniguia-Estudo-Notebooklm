# Miniguia-Estudo-Notebooklm
Caderno temático de Finanças Pessoais IA-Desafios DIO Notebooklm
# 📒 Miniguia de Estudos com NotebookLM — Finanças Pessoais

> **Desafio de Projeto — DIO | IA Generativa**  
> Caderno temático construído com o NotebookLM usando fontes abertas brasileiras sobre finanças pessoais, com curadoria de fontes, engenharia de prompts e entrega de um miniguia estruturado.

---

## 📌 Sumário

- [Contexto e Objetivos](#contexto-e-objetivos)
- [Curadoria de Fontes](#curadoria-de-fontes)
- [Engenharia de Prompts e Cicatrizes](#engenharia-de-prompts-e-cicatrizes)
- [Miniguia de Estudo](#miniguia-de-estudo)
  - [Resumos Estruturados](#resumos-estruturados)
  - [Glossário](#glossário)
  - [Prompts Reutilizáveis](#prompts-reutilizáveis)
- [Reflexão Final](#reflexão-final)

---

## Contexto e Objetivos

### Tema escolhido: **Finanças Pessoais para Iniciantes**

Escolhi esse tema porque a educação financeira ainda é pouco difundida no Brasil — segundo dados do Banco Central, grande parte da população não possui reserva de emergência e convive com dívidas de alto custo como o cartão de crédito rotativo. O NotebookLM foi usado como ferramenta de aprendizagem ativa, conectando fontes oficiais e extraindo conhecimento de forma organizada e crítica.

### Objetivos de Estudo

| Nível Cognitivo | Objetivo |
|---|---|
| **Compreensão** | Entender a diferença entre renda, gastos, poupança e investimento |
| **Compreensão** | Distinguir juros simples de compostos e suas implicações práticas |
| **Compreensão** | Identificar ativos e passivos no contexto pessoal |
| **Aplicação** | Montar um orçamento pessoal usando a regra 50-30-20 |
| **Aplicação** | Calcular o tamanho ideal de uma reserva de emergência |
| **Análise** | Comparar rendimentos: poupança × Tesouro Selic × CDB |
| **Análise** | Relacionar inflação ao poder de compra dos investimentos |
| **Síntese** | Elaborar um plano financeiro pessoal de 6 meses |

---

## Curadoria de Fontes

Foram selecionadas **5 fontes abertas** de instituições públicas brasileiras, todas disponíveis gratuitamente e com linguagem acessível para iniciantes.

### Fonte 1 — Tesouro Direto: Guia do Investidor Iniciante
- **Instituição:** Tesouro Nacional (Governo Federal)
- **Formato:** PDF
- **Link:** [https://www.tesourodireto.com.br/data/files/63/A7/0E/8B/7DFCE710EFE0EE57A8A809C2/Guia_do_Investidor_Iniciante.pdf](https://www.tesourodireto.com.br/data/files/63/A7/0E/8B/7DFCE710EFE0EE57A8A809C2/Guia_do_Investidor_Iniciante.pdf)
- **Por que escolhi:** Explica os tipos de título público, rentabilidade, liquidez e o passo a passo para investir pela primeira vez. Linguagem simples e oficial.

### Fonte 2 — Série "Vida e Dinheiro" — CVM Educacional
- **Instituição:** Comissão de Valores Mobiliários (CVM)
- **Formato:** Texto aberto (web)
- **Link:** [https://www.investidor.gov.br/menu/Menu_Investidor/educando/vida_dinheiro.html](https://www.investidor.gov.br/menu/Menu_Investidor/educando/vida_dinheiro.html)
- **Por que escolhi:** Portal regulatório com módulos sobre orçamento, poupança e crédito. Conteúdo didático e validado por autoridade financeira.

### Fonte 3 — Programa de Educação Financeira — BCB
- **Instituição:** Banco Central do Brasil
- **Formato:** PDF
- **Link:** [https://www.bcb.gov.br/content/cidadaniafinanceira/documentos_cidadania/Cuidando_do_seu_dinheiro_Gestao_de_Financas_Pessoais/cartilha_cidadania_financeira.pdf](https://www.bcb.gov.br/content/cidadaniafinanceira/documentos_cidadania/Cuidando_do_seu_dinheiro_Gestao_de_Financas_Pessoais/cartilha_cidadania_financeira.pdf)
- **Por que escolhi:** Cartilha oficial sobre planejamento do orçamento familiar e sistema financeiro nacional. Referência primária e gratuita.

### Fonte 4 — ENEF: Estratégia Nacional de Educação Financeira
- **Instituição:** ENEF (interministerial)
- **Formato:** Relatório/PDF
- **Link:** [https://www.bcb.gov.br/content/cidadaniafinanceira/documentos_cidadania/Estrategia_Nacional_Educacao_Financeira_ENEF/Relatorio_ENEF.pdf](https://www.bcb.gov.br/content/cidadaniafinanceira/documentos_cidadania/Estrategia_Nacional_Educacao_Financeira_ENEF/Relatorio_ENEF.pdf)
- **Por que escolhi:** Define as competências financeiras básicas esperadas para cidadãos brasileiros. Ótimo para contextualizar o que é "ser financeiramente educado".

### Fonte 5 — Como Organizar suas Finanças — SEBRAE
- **Instituição:** SEBRAE
- **Formato:** Texto aberto (web)
- **Link:** [https://www.sebrae.com.br/sites/PortalSebrae/artigos/como-organizar-as-suas-financas-pessoais,cc9836627a963410VgnVCM1000003b74010aRCRD](https://www.sebrae.com.br/sites/PortalSebrae/artigos/como-organizar-as-suas-financas-pessoais,cc9836627a963410VgnVCM1000003b74010aRCRD)
- **Por que escolhi:** Guia prático com ferramentas de controle de gastos e orientações para quitar dívidas. Linguagem direta e aplicável ao cotidiano.

---

## Engenharia de Prompts e Cicatrizes

Esta seção documenta as perguntas testadas, as variações de prompts, as respostas obtidas e os problemas encontrados ao longo do processo de aprendizagem com o NotebookLM.

---

### Prompt 1 — Exploração inicial

**Versão 1 (genérica — não funcionou bem):**
> "Me fale sobre finanças pessoais."

**Problema:** A resposta foi muito ampla, sem referência às fontes específicas e sem estrutura. A IA "vagou" pelo tema sem foco.

**Versão 2 (melhorada):**
> "Com base nas fontes carregadas, quais são os três conceitos mais importantes sobre finanças pessoais? Explique cada um com exemplos práticos do cotidiano brasileiro e cite qual documento os aborda."

**Resposta obtida (resumida):**
- *Orçamento pessoal* — citado na cartilha do BCB e no guia do SEBRAE. Exemplo: registrar todos os gastos do mês, incluindo café e transporte por aplicativo.
- *Juros compostos* — citado no Guia do Tesouro Direto. Exemplo: o rotativo do cartão cobra juros sobre os juros do mês anterior.
- *Reserva de emergência* — citado na série CVM. Recomendação: manter 3 a 6 meses de despesas em Tesouro Selic.

**Aprendizado:** Prompts específicos, com pedido de citação de fonte, produziram respostas muito mais úteis e verificáveis.

---

### Prompt 2 — Comparação de conceitos

**Versão 1:**
> "Qual é a diferença entre poupar e investir?"

**Problema:** A resposta veio sem referência às fontes. Parecia resposta genérica da IA, não do material carregado.

**Versão 2:**
> "Com base nas fontes disponíveis no caderno, qual é a diferença conceitual entre poupar e investir? Em qual(is) documento(s) essa distinção aparece?"

**Resposta obtida (resumida):**
Segundo a cartilha do BCB (Fonte 3), poupar é a ação de reservar parte da renda sem necessariamente buscar rentabilidade acima da inflação — como deixar dinheiro na conta corrente. Investir, por sua vez, é alocar esses recursos em instrumentos financeiros que gerem rendimento real. A CVM (Fonte 2) reforça que guardar na poupança pode ser uma forma de poupar, mas não necessariamente de investir, dado que em períodos de inflação alta a poupança pode render abaixo da inflação.

**Aprendizado:** Pedir que o NotebookLM indique a fonte torna a resposta auditável e treina o pensamento crítico sobre o que é conteúdo do material vs. inferência da IA.

---

### Prompt 3 — Simplificação (variação de público-alvo)

**Versão 1:**
> "Explique juros compostos."

**Problema:** Resposta técnica demais para um iniciante.

**Versão 2:**
> "Explique o conceito de juros compostos como se estivesse falando com um jovem de 16 anos que nunca estudou finanças. Use um exemplo com compra parcelada no cartão. Cite a fonte."

**Resposta obtida (resumida):**
Imagine que você comprou um celular em 12 vezes no cartão e não pagou a fatura. No mês seguinte, o banco cobra juros não só sobre o valor original — cobra também sobre os juros que já acumularam. É como uma bola de neve que cresce cada vez mais rápido. O Guia do Tesouro Direto (Fonte 1) usa essa lógica para mostrar que, quando você investe, os juros compostos trabalham *a seu favor* — mas no crédito, trabalham *contra* você.

**Aprendizado:** Especificar o perfil do público-alvo no prompt muda completamente o tom e a acessibilidade da resposta.

---

### Prompt 4 — Análise crítica (troubleshooting)

**Versão 1:**
> "As fontes têm alguma contradição?"

**Problema:** O NotebookLM respondeu que "não identificou contradições relevantes" — resposta vaga e insatisfatória.

**Versão 2:**
> "Alguma das fontes apresenta perspectivas diferentes sobre o mesmo tema? Por exemplo: sobre a poupança como instrumento de investimento — as fontes concordam ou divergem? Cite trecho e documento."

**Resposta obtida (resumida):**
Há uma diferença de ênfase: a cartilha do BCB (Fonte 3) posiciona a poupança como um primeiro passo válido para quem ainda não tem o hábito de guardar dinheiro. Já o portal da CVM (Fonte 2) e o Guia do Tesouro Direto (Fonte 1) são mais enfáticos ao mostrar que, em ambientes de Selic alta, o Tesouro Selic oferece rendimento superior à poupança com liquidez equivalente, sugerindo que a poupança não é a melhor opção para a reserva de emergência.

**Aprendizado:** Perguntas abertas e genéricas produzem respostas superficiais. Perguntas que simulam uma tensão ou contradição específica forçam o modelo a ir mais fundo nas fontes.

---

### Prompt 5 — Lacunas do material

**Prompt:**
> "O que as fontes não cobrem sobre finanças pessoais? Quais temas importantes estão ausentes e que fontes você recomendaria para completar o caderno?"

**Resposta obtida (resumida):**
As fontes focam no básico e no contexto brasileiro. Lacunas identificadas:
- Investimentos em renda variável (ações, FIIs) — não abordados
- Planejamento de aposentadoria (PGBL/VGBL) — mencionado superficialmente
- Finanças comportamentais e vieses cognitivos — ausentes
- Educação financeira para MEI e autônomos — não coberta

**Aprendizado:** Essa pergunta foi uma das mais valiosas. Ela revelou os limites das fontes e ajudou a planejar uma segunda versão do caderno temático mais completa.

---

## Miniguia de Estudo

### Resumos Estruturados

#### Tema 1 — Orçamento Pessoal

O orçamento é o registro sistemático de todas as receitas e despesas em um período. Permite enxergar com clareza para onde o dinheiro vai e tomar decisões financeiras conscientes.

**Regra 50-30-20:**
- **50%** da renda líquida para necessidades (moradia, alimentação, transporte, saúde)
- **30%** para desejos (lazer, assinaturas, roupas, restaurantes)
- **20%** para poupança e investimentos (reserva de emergência, objetivos financeiros)

> ⚠️ **Atenção aos gastos invisíveis:** assinaturas esquecidas e pequenas compras diárias (café, aplicativos de entrega) costumam ser os principais vilões do orçamento. O registro diário é a principal ferramenta de controle.

---

#### Tema 2 — Juros e Dívidas

**Juros simples vs. compostos:**

| Tipo | Fórmula | Comportamento |
|---|---|---|
| Simples | J = P × i × t | Cresce linearmente |
| Compostos | M = P × (1 + i)^t | Cresce exponencialmente |

Os juros compostos são aliados em investimentos e inimigos em dívidas. O rotativo do cartão de crédito pode ultrapassar **400% ao ano** — uma das modalidades mais caras do mercado.

**Estratégia de quitação de dívidas:**
1. Liste todas as dívidas com taxa de juros
2. Priorize quitar a de maior taxa primeiro (método avalanche)
3. Evite contrair novas dívidas antes de quitar as antigas
4. Negocie diretamente com a instituição — taxas menores são frequentes em acordos

---

#### Tema 3 — Reserva de Emergência e Primeiros Investimentos

**Reserva de emergência:**
- Montante equivalente a **3 a 6 meses** de despesas mensais
- Deve estar em investimento com **liquidez diária** (resgate a qualquer momento)
- Opções recomendadas: Tesouro Selic ou CDB com liquidez diária (cobertos pelo FGC até R$ 250 mil)

**Comparativo: Poupança × Tesouro Selic × CDB**

| Produto | Rendimento aprox. | Liquidez | Garantia | IR |
|---|---|---|---|---|
| Poupança | 70% da Selic | Diária (aniversário) | FGC até R$ 250k | Isento |
| Tesouro Selic | ~100% da Selic | D+1 | Governo Federal | Tabela regressiva |
| CDB 100% CDI | ~100% da Selic | Varia | FGC até R$ 250k | Tabela regressiva |

> Quando a Selic está acima de 8,5% ao ano, o Tesouro Selic rende mais que a poupança com segurança equivalente.

---

### Glossário

| Termo | Definição |
|---|---|
| **Ativo** | Bem ou direito que gera renda ou pode ser convertido em dinheiro |
| **Passivo** | Dívida ou obrigação financeira que reduz o patrimônio |
| **Liquidez** | Facilidade de converter um investimento em dinheiro sem perda de valor |
| **Selic** | Taxa básica de juros da economia brasileira, definida pelo Banco Central |
| **CDI** | Certificado de Depósito Interbancário; referência para rentabilidade de muitos investimentos |
| **Inflação** | Aumento geral e contínuo dos preços, que corrói o poder de compra |
| **Rentabilidade** | Retorno percentual obtido em um investimento em determinado período |
| **Risco** | Probabilidade de não obter o retorno esperado ou perder parte do capital |
| **Diversificação** | Distribuir recursos em diferentes investimentos para reduzir o risco total |
| **Juro composto** | Juros calculados sobre o principal mais os juros acumulados anteriormente |
| **Juro simples** | Juros calculados sempre sobre o valor original, sem capitalização |
| **Tesouro Selic** | Título público de baixo risco que acompanha a taxa Selic |
| **CDB** | Certificado de Depósito Bancário; investimento de renda fixa emitido por bancos |
| **FGC** | Fundo Garantidor de Créditos; garante até R$ 250 mil por instituição em caso de falência |
| **Orçamento** | Planejamento das receitas e despesas em determinado período |
| **Receita** | Toda entrada de dinheiro: salário, freelances, aluguéis recebidos |
| **Despesa fixa** | Gasto recorrente com valor previsível (aluguel, plano de saúde) |
| **Despesa variável** | Gasto que oscila conforme o comportamento e escolhas do mês |
| **Reserva de emergência** | Montante de 3 a 6 meses de despesas em aplicação de alta liquidez |
| **Patrimônio líquido** | Diferença entre tudo que se possui (ativos) e tudo que se deve (passivos) |
| **IOF** | Imposto sobre Operações Financeiras, cobrado em resgates antes de 30 dias |
| **IR regressivo** | Alíquota de Imposto de Renda que diminui conforme o prazo de aplicação |
| **Amortização** | Pagamento progressivo de uma dívida, reduzindo gradualmente o saldo devedor |
| **Inadimplência** | Atraso ou falta de pagamento de uma obrigação no prazo acordado |
| **Score de crédito** | Pontuação que indica o histórico de pagamentos e a probabilidade de honrar compromissos |

---

### Prompts Reutilizáveis

Conjunto de prompts testados e refinados para usar em futuras revisões no NotebookLM ou em qualquer IA generativa com acesso às fontes.

#### Exploração do Material

```
Com base nas fontes carregadas, quais são os três conceitos mais importantes 
sobre [TEMA]? Explique cada um com exemplos práticos do cotidiano brasileiro 
e cite qual documento os aborda.
```

```
Com base nas fontes disponíveis, qual é a diferença entre [CONCEITO A] e 
[CONCEITO B]? Em qual(is) documento(s) essa distinção aparece?
```

#### Aprendizado Ativo

```
Crie 5 perguntas de revisão sobre [TEMA] com base nas fontes. 
Depois, apresente as respostas esperadas com referência ao documento de origem.
```

```
Explique o conceito de [CONCEITO] como se estivesse falando com um jovem de 
16 anos que nunca estudou finanças. Use um exemplo com situação do dia a dia. 
Cite a fonte que embasou a explicação.
```

```
Apresente um mapa mental em texto com os tópicos principais cobertos pelas 
fontes sobre [TEMA], organizados do mais básico ao mais avançado.
```

#### Pensamento Crítico

```
Alguma das fontes apresenta perspectivas diferentes sobre [TEMA]? 
Existe alguma tensão ou diferença de ênfase entre os documentos? 
Cite trechos e documentos específicos.
```

```
O que as fontes não cobrem sobre [TEMA]? Quais temas importantes estão ausentes 
e que tipos de fontes você recomendaria para completar o caderno?
```

#### Aplicação Prática

```
Com base nas fontes, crie um plano de ação em [N] semanas para alguém que 
está começando a [OBJETIVO] do zero. Estruture por semana com ações concretas.
```

```
Simule uma situação: tenho [VALOR] de reserva de emergência e [VALOR] sobrando 
por mês. O que as fontes recomendam para os próximos 12 meses? Seja específico 
em produtos e percentuais.
```

```
Resuma o que aprendi sobre [TEMA] em no máximo 5 frases, como se fosse explicar 
para um amigo. Use apenas conceitos presentes nas fontes carregadas.
```

---

## Reflexão Final

Este projeto mostrou que a IA generativa, quando usada de forma estruturada, vai muito além de um "buscador glorificado". O NotebookLM funcionou como um tutor contextualizado — capaz de conectar informações entre fontes, identificar divergências e simplificar conceitos sem perder a referência de origem.

O maior aprendizado foi sobre **engenharia de prompts**: prompts vagos geram respostas genéricas. Prompts específicos — com contexto, formato esperado, público-alvo e pedido de citação — geram respostas verificáveis, úteis e auditáveis.

A prática de registrar as "cicatrizes" (as versões que não funcionaram e por quê) foi fundamental para desenvolver senso crítico sobre o que a IA faz bem e onde ela falha. Esse raciocínio transparente é o que diferencia um usuário passivo de um profissional que usa IA como ferramenta de alto desempenho.

---

*Projeto desenvolvido como parte do Desafio de Projeto da DIO — IA Generativa.*  
*Tema: Finanças Pessoais para Iniciantes | Ferramenta: NotebookLM
