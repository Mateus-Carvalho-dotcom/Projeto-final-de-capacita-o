# Projeto-final-de-capacita-o
# A Bolha da Inteligência Artificial e suas Possíveis Conexões com as Bolhas Imobiliárias
nomes: Mateus Carvalho Ferreira
Bernardo
Otávio Cabral

## 1. Problema de pesquisa

O projeto busca investigar se a recente valorização das empresas relacionadas à inteligência artificial apresenta características semelhantes às observadas em episódios históricos de bolhas imobiliárias, especialmente a crise do mercado imobiliário norte-americano de 2008.

A questão central é: em que medida os mecanismos econômicos e financeiros associados à formação de bolhas imobiliárias podem ser identificados no atual ciclo de investimentos e valorização das empresas de inteligência artificial?

Para responder a essa pergunta, pretende-se analisar a evolução dos preços dos ativos, as expectativas dos investidores, a expansão dos investimentos, os indicadores de endividamento e a relação entre o valor de mercado das empresas e seus fundamentos econômicos.

Além disso, busca-se identificar semelhanças e diferenças entre os dois fenômenos, considerando que, enquanto a crise imobiliária de 2008 esteve fortemente associada à expansão do crédito hipotecário e à alavancagem financeira, o atual ciclo de IA apresenta características próprias, relacionadas às expectativas de crescimento tecnológico, aos investimentos em infraestrutura e à valorização das empresas do setor.

## 2. Motivação

O tema é relevante devido ao crescimento expressivo dos investimentos em inteligência artificial e à valorização de empresas diretamente relacionadas ao desenvolvimento dessa tecnologia. Esse movimento tem despertado discussões sobre a sustentabilidade das avaliações de mercado e a possibilidade de formação de uma bolha especulativa.

A comparação com a crise imobiliária de 2008 permite investigar como expectativas excessivamente otimistas, expansão do financiamento, comportamento dos investidores e valorização dos ativos podem contribuir para a formação de desequilíbrios financeiros.

Embora os mercados imobiliário e de tecnologia apresentem diferenças estruturais, ambos podem ser analisados a partir de conceitos econômicos comuns, como ciclos de crédito, especulação, expectativas adaptativas, comportamento de manada e divergência entre preços de mercado e fundamentos econômicos.

Dessa forma, o projeto pretende contribuir para uma melhor compreensão dos riscos associados ao atual ciclo de investimentos em inteligência artificial, utilizando ferramentas estatísticas e econométricas para investigar possíveis padrões de comportamento semelhantes aos observados em crises anteriores.

## 3. Dados e bases de dados

Serão utilizadas bases de dados públicas, com preferência por séries históricas que permitam comparar os períodos anteriores e posteriores à crise imobiliária de 2008 com o ciclo recente de valorização da inteligência artificial.

As principais fontes de dados serão:

**a) FRED (Federal Reserve Economic Data)**

- Índices de preços de ações, especialmente S&P 500 e Nasdaq.
- Taxas de juros e indicadores de condições financeiras.
- Indicadores de crédito e endividamento.
- Dados relacionados ao mercado imobiliário norte-americano.
- Indicadores macroeconômicos, como inflação e crescimento econômico.

**b) BIS (Bank for International Settlements)**

- Índices de preços reais e nominais de imóveis residenciais.
- Indicadores de crédito concedido ao setor privado.
- Relação entre crédito e PIB.
- Séries históricas que permitem comparar diferentes ciclos imobiliários.

**c) Dados financeiros das empresas de tecnologia**

Serão analisadas empresas relevantes para o desenvolvimento da inteligência artificial, como Nvidia, Microsoft, Alphabet, Amazon e Meta.

Serão considerados indicadores como:

- Valor de mercado (Market Capitalization).
- Receita e crescimento da receita.
- Lucro líquido e margens operacionais.
- Indicadores de valuation, como P/L (Price-to-Earnings).
- Investimentos em capital (CAPEX), especialmente em infraestrutura e data centers.

Esses dados poderão ser obtidos por meio de relatórios financeiros, da SEC EDGAR e de plataformas de dados financeiros.


## 4. Análises técnicas e ferramentas

O projeto será desenvolvido principalmente em Python ou R, utilizando bibliotecas de análise de dados, estatística e visualização.

As análises serão divididas em cinco etapas:

**1. Análise exploratória dos dados (EDA)**

- Organização e tratamento das séries históricas.
- Análise descritiva das variáveis.
- Construção de gráficos de evolução temporal.
- Identificação de tendências, períodos de valorização acelerada e possíveis pontos de inflexão.

**2. Análise de retornos e volatilidade**

- Cálculo dos retornos percentuais e logarítmicos dos ativos.
- Análise da volatilidade histórica.
- Comparação dos períodos de valorização e desvalorização.
- Identificação de possíveis períodos de maior instabilidade financeira.

**3. Análise de correlação**

- Cálculo da correlação de Pearson entre indicadores financeiros e macroeconômicos.
- Matrizes de correlação para identificar relações entre valorização dos ativos, crédito, juros e indicadores imobiliários.
- Análise de correlações móveis (rolling correlation), permitindo observar como essas relações se modificam ao longo do tempo.

**4. Análise de valuation e fundamentos econômicos**

- Comparação entre o crescimento do valor de mercado e o crescimento das receitas e dos lucros das empresas.
- Análise da evolução de múltiplos financeiros, especialmente P/L.
- Investigação da relação entre investimentos em infraestrutura de IA e resultados financeiros das empresas.
- Comparação entre a valorização dos ativos e os indicadores fundamentais da economia.

**5. Análise comparativa dos ciclos financeiros**

- Comparação entre o período anterior à crise imobiliária de 2008 e o ciclo recente de valorização da inteligência artificial.
- Identificação de padrões semelhantes de valorização acelerada e expansão de investimentos.
- Análise da relação entre expansão do crédito, expectativas de crescimento e preços dos ativos.
- Quando houver dados suficientes, aplicação de testes estatísticos para investigar comportamentos explosivos nas séries temporais.

**Ferramentas e bibliotecas:**

- Python: linguagem principal de programação.
- Pandas e NumPy: manipulação e tratamento dos dados.
- Matplotlib e Seaborn: construção de gráficos e visualizações.
- Statsmodels: análises estatísticas, correlações e modelos econométricos.
- Google Colab: ambiente de desenvolvimento e documentação das análises.

## 5. Resultados esperados

Espera-se identificar possíveis semelhanças entre o ciclo atual de investimentos em inteligência artificial e os mecanismos observados em bolhas imobiliárias anteriores, especialmente no que diz respeito à valorização acelerada dos ativos, às expectativas de crescimento e à expansão dos investimentos.

A partir das análises estatísticas e econométricas, pretende-se investigar se a valorização das empresas de IA está acompanhada por crescimento proporcional de seus fundamentos econômicos ou se existem sinais de uma possível desconexão entre preços de mercado e resultados financeiros.

Também se espera identificar diferenças estruturais entre os dois episódios, principalmente em relação às fontes de financiamento, aos níveis de alavancagem e à natureza dos ativos envolvidos.

Por fim, o projeto busca avaliar se os indicadores analisados apresentam características compatíveis com processos de formação de bolhas financeiras, sem pressupor que exista necessariamente uma bolha no mercado de inteligência artificial ou que uma eventual correção tenha consequências semelhantes às da crise de 2008.

O resultado final será uma análise comparativa baseada em dados, gráficos e métodos estatísticos, buscando compreender os riscos financeiros associados ao atual ciclo de expansão da inteligência artificial.
