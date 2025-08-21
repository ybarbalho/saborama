# Saborama: startup de venda de produtos alimentícios 🍔🥡

O **Saborama** é um aplicativo consolidado de venda de produtos alimentícios, com **bom alcance e estabilidade no mercado**. Apesar de o uso do app pelos clientes se manter regular, o **departamento de marketing sugere uma atualização no design**, com o objetivo de **aumentar vendas e lucros**.

Neste projeto, analisamos o impacto da **implementação de uma nova fonte no aplicativo** utilizando um experimento do tipo **A/A/B**:

- Grupo A1 (controle) → versão antiga do aplicativo (fonte antiga)
- Grupo A2 (controle) → versão antiga do aplicativo (fonte antiga)
- Grupo B (teste) → versão com a nova fonte aplicada

## 📑 Índice

- 🔭 [Visão Geral](#visao-geral)
- 🔧 [Recursos](#recursos)
- 📊 [Análises Realizadas](#analises-realizadas)
- 🎯 [Conclusão Final](#conclusao-final)

---

<a id='visao-geral'></a>
## 🔭 Visão Geral

O objetivo deste estudo é **avaliar se a mudança de fonte no aplicativo tem efeito significativo no comportamento de compra dos usuários**.

Para isso, realizamos um experimento controlado (A/A/B) e aplicamos técnicas de análise de dados para **comparar o desempenho entre os grupos**, verificando semelhanças e diferenças estatisticamente relevantes.

<a id='recursos'></a>
## 🔧 Recursos

- **Pandas** → limpeza, filtragem e manipulação de dados.
- **Matplotlib (Pyplot)** → visualização de vendas, frequências e comparações entre grupos.
- **SciPy** → análise estatística e testes de hipóteses (Z-test, comparação de proporções).

<a id='analises-realizadas'></a>
## 📊 Análises Realizadas

### 🧹 Limpeza e tratamento de dados

- Remoção de registros duplicados e inconsistentes
- Normalização de formatos de datas e valores

### 📈 Filtragem do período de maior demanda

- Seleção das semanas com **maior volume de vendas** para análise mais representativa

### 🔢 Análise de frequências

- Contagem de vendas por grupo
- Identificação de padrões no comportamento dos usuários

### 🧪 Teste de hipóteses

- Comparação entre grupos A1, A2 e B
- Avaliação se diferenças de vendas são estatisticamente significativas

<a id='conclusao-final'></a>
## 🎯 Conclusão Final

- **Nenhuma alteração significativa detectada:** Durante o período do teste, não foi possível identificar mudanças relevantes no comportamento dos usuários após a implementação da nova fonte no aplicativo.

- **Período de teste insuficiente:** O tempo do experimento foi curto, portanto não é possível tirar conclusões definitivas. Recomendamos prolongar o teste por mais uma ou duas semanas e acompanhar os resultados para identificar possíveis mudanças futuras.

- **Oportunidades de melhoria na navegação:** Foi observado um **gancho na transição entre a página principal e a tela de promoções**. Sugerimos promover esta tela para aumentar a captação de clientes interessados nas ofertas. A **página de Tutorial** teve pouca interação. É importante avaliar se isso se deve a dificuldade de acesso ou se o aplicativo é intuitivo o suficiente para que o tutorial não seja necessário.

- **Próximos passos recomendados:**
1. Prolongar o período de teste A/A/B.
2. Monitorar métricas de vendas e engajamento.
3. Avaliar ajustes na navegação e promoção de telas estratégicas.
4. Analisar a interação com a página de Tutorial para otimização da experiência do usuário.
