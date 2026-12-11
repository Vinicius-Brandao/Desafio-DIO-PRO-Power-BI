# Desafio-DIO-PRO-Power-BI
Analisando dados de um dashboard de vendas no Power BI
Primeiro desafio de visualização da formação Power BI Analyst da DIO. O relatório usa a amostra Financial Sample da Microsoft para analisar 700 registros de vendas em cinco países, entre setembro de 2013 e dezembro de 2014.
Páginas do relatório
Página	Análise
Vendas	Cinco indicadores, evolução mensal e vendas líquidas por produto, segmento e país. Os filtros permitem escolher período, mercado e segmento.
Lucro detalhado	Lucro e margem, gráfico de cascata por trimestre, árvore de decomposição, barras por produto e treemap por segmento.
Países e segmentos	Dois mapas com vendas, unidades e lucro por país, uma pizza com a composição do lucro positivo e uma tabela com o resultado de todos os segmentos.


Na terceira página, passe o mouse no primeiro mapa para consultar vendas líquidas e unidades vendidas. O segundo mapa exibe lucro por país e traz vendas e margem na dica. O tamanho das bolhas representa o indicador de cada mapa. Os dois usam coordenadas e uma base cartográfica incorporada. A pizza considera os segmentos com lucro positivo. A tabela apresenta também os prejuízos.

As duas primeiras páginas recriam as análises do relatório da aula em português. A comparação de lucro por produto usa barras, e a visão de vendas concentra os recortes de segmento e país em barras e treemap.
Resultados no período completo
Indicador	Total
Vendas líquidas	US$ 118.726.350,26
Unidades vendidas	1.125.806
Descontos	US$ 9.205.248,24
Custo das vendas	US$ 101.832.648,00
Lucro	US$ 16.893.702,26
Margem de lucro	14,23%


- Estados Unidos lideraram as vendas, com US$ 25,03 milhões. França liderou o lucro, com US$ 3,78 milhões.
- Paseo liderou em vendas (US$ 33,01 milhões) e em lucro (US$ 4,80 milhões).
- Governo teve o maior lucro entre os segmentos (US$ 11,39 milhões). Grandes empresas registraram prejuízo de US$ 614.545,62.
Dados e medidas
A consulta do Power Query lê a tabela financials, remove espaços dos cabeçalhos, converte tipos e traduz os rótulos de país, segmento e desconto. O modelo liga a tabela de vendas a um calendário e a uma dimensão de mercados. A planilha original está em dados/Financial Sample.xlsx e a consulta usa uma cópia incorporada para que o relatório possa ser atualizado em outro computador.

As medidas DAX somam Sales, Profit, Units Sold, Discounts e COGS. A margem divide o lucro pelas vendas líquidas no filtro selecionado. O volume preserva as unidades fracionárias existentes na amostra e os valores monetários são apresentados em USD.
Abrir e entregar
1. Abra Analise de Vendas - DIO.pbix no Power BI Desktop. Use as três abas inferiores para navegar e os filtros para explorar os dados.
2. Envie o conteúdo deste pacote para seu repositório no GitHub, com este README na raiz. Copie o link do repositório para o campo de entrega do desafio na DIO.
3. Se o curso solicitar também um link do relatório, use Página Inicial → Publicar no Power BI Desktop e selecione o espaço de trabalho da sua conta. Para incluir a versão interativa em uma apresentação, use o suplemento Power BI no PowerPoint com o link do relatório publicado.
Referências
- Repositório da formação e relatório de referência
- Financial Sample no Microsoft Learn
- Natural Earth, base cartográfica de domínio público
- Suplemento do Power BI para PowerPoint
