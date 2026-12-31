
# PORSCHE MARKET INTELLIGENCE — DASHBOARD DE VENDAS

## Sobre o projeto

Este projeto consiste em uma dashboard interativa desenvolvida em HTML, com o objetivo de analisar dados de vendas de veículos Porsche e transformar os registros da base em informações úteis para a análise de mercado.

A proposta é facilitar a visualização do desempenho comercial, permitindo observar os modelos mais vendidos por estado e acompanhar a evolução das vendas ao longo do tempo.

A dashboard foi desenvolvida em um único arquivo HTML, reunindo estrutura, estilos e funcionalidades, sem depender de um repositório ou aplicação-base.

## Objetivo da análise

A dashboard foi estruturada para responder a duas perguntas de negócio:

**1. Qual modelo de carro teve maior venda em cada estado?**

A análise agrupa as vendas por estado e identifica o modelo com maior quantidade de registros em cada região. Dessa forma, é possível observar quais modelos apresentam maior destaque em diferentes mercados.

**2. Quantas vendas foram realizadas dentro de determinado intervalo de tempo?**

A análise considera o período selecionado nos filtros e apresenta a quantidade de vendas correspondente. A evolução mensal também permite identificar períodos com maior ou menor volume de comercialização.

## Indicadores apresentados

A dashboard possui quatro indicadores principais:

- **Vendas no recorte:** quantidade de registros considerados após a aplicação dos filtros.
- **Estados com vendas:** número de estados presentes no resultado filtrado.
- **Modelo líder:** modelo com maior quantidade de vendas no período e nos estados selecionados.
- **Melhor mês:** mês que apresentou o maior volume de vendas.

## Filtros e interatividade

Foram implementados filtros para permitir diferentes recortes da análise:

- **Mês inicial:** define o início do período analisado.
- **Mês final:** define o término do período analisado.
- **Estados:** permite selecionar um ou mais estados para restringir os resultados.
- **Limpar filtros:** restaura a visualização sem restrições de período ou estado.

Os indicadores e gráficos são atualizados automaticamente conforme os filtros são alterados.

## Visualizações

A dashboard apresenta duas visualizações principais:

**Modelo líder por estado**

Exibe, para cada estado, o modelo que possui o maior volume de vendas. A quantidade de registros é apresentada junto a uma representação gráfica, facilitando a comparação regional.

**Evolução mensal**

Apresenta a quantidade de vendas por mês dentro do período selecionado. O mês com maior volume recebe um destaque visual, facilitando a identificação de períodos de melhor desempenho.

## Melhorias implementadas

Durante o desenvolvimento, foram realizadas melhorias para ampliar a flexibilidade e a confiabilidade da dashboard:

- **Filtro por intervalo de tempo:** permite analisar as vendas entre diferentes meses, sem restringir a análise a um período fixo.
- **Atualização da base de dados:** inclusão de um seletor de arquivo CSV para carregar uma nova base diretamente pela interface.
- **Identificação automática do separador CSV:** o sistema reconhece arquivos separados por vírgula, ponto e vírgula ou tabulação.
- **Validação dos registros:** linhas com campos ausentes, valores inválidos ou datas inválidas são descartadas integralmente.
- **Atualização dinâmica:** gráficos e indicadores são recalculados após a aplicação dos filtros ou o carregamento de uma nova base.

## Tratamento dos dados

A dashboard utiliza os campos sanitizados da base de dados, incluindo:

- Data da venda;
- Modelo do veículo;
- Ano do modelo;
- Preço de venda;
- Quilometragem;
- Método de pagamento;
- Cidade;
- Estado;
- Status de entrega.

Para garantir maior consistência nas análises, somente registros com todos os campos preenchidos e válidos são considerados.

Na base incorporada ao HTML, existem 100 registros, dos quais 76 atendem aos critérios de validação. Os demais são descartados automaticamente.

## Tecnologias e recursos utilizados

- **HTML:** estrutura da dashboard.
- **CSS:** identidade visual, organização dos elementos e adaptação para diferentes tamanhos de tela.
- **JavaScript:** processamento dos dados, aplicação dos filtros, validação dos registros e atualização dos indicadores e gráficos.
- **CSV:** formato utilizado para importar e atualizar a base de dados.

## Identidade visual

O projeto utiliza uma identidade visual inspirada no universo Porsche, com uma interface de aparência tecnológica e elementos de alto contraste.

A paleta combina:

- Preto e azul-escuro para o fundo e os painéis;
- Vermelho para destaques, indicadores e elementos gráficos;
- Tons de cinza e azul-claro para textos auxiliares e informações secundárias.

A interface foi organizada para manter a leitura clara dos indicadores e facilitar a comparação entre regiões e períodos.

## Considerações finais

O projeto demonstra como uma base de dados de vendas pode ser transformada em uma ferramenta interativa de análise de mercado.

A combinação de indicadores, gráficos e filtros permite explorar o desempenho dos modelos Porsche por região e período, enquanto a possibilidade de carregar uma nova base CSV amplia a flexibilidade de utilização da ferramenta.
