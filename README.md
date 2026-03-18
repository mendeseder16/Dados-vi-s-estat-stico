# Dados-vi-s-estat-stico

 Modificações com Viés Estatístico
Análise de Tendência com Linha de Regressão: Em vez de apenas um gráfico de linha comum, adicione uma Linha de Tendência (disponível no painel de Análise do visual) para identificar se o crescimento é estatisticamente consistente.

Distribuição e Outliers (Box Plot): Substitua ou adicione um gráfico de dispersão ou Box Plot para visualizar a variabilidade dos dados e identificar valores atípicos (outliers) que podem estar distorcendo a média.

Médias Móveis vs. Valor Real: Utilize DAX para criar uma Média Móvel (ex: 3 meses). Isso suaviza flutuações sazonais e permite ver a direção real do negócio.

Gráfico de Pareto: Aplique a regra 80/20 para identificar quais 20% dos produtos ou clientes geram 80% do seu lucro/faturamento.

2. Implementação Técnica (DAX e Visuais)
Para trazer esse viés, você precisará destas fórmulas:
Média Móvel (3 Meses):
dax
Media Movel 3M = 
AVERAGEX(
    DATESINPERIOD('Dim_Data'[Data], LASTDATE('Dim_Data'[Data]), -3, MONTH),
    [Total Sales]
)


Cálculo de Desvio Padrão (Variabilidade):
dax
Desvio Padrao Vendas = STDEV.P('Fato_Vendas'[Valor])
Use o código com cuidado.

3. Limpeza de Dados: No Power Query, certifique-se de que não há valores nulos que possam enviesar a média.
Narrativa Inteligente: Adicione o visual de "Narrativa Inteligente" (Smart Narrative) do Power BI ao lado do gráfico de Pareto para que a ferramenta gere automaticamente um resumo textual dos principais motivadores dos dados
