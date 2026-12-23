# Data Dictionary

This is a partial dictionary of fields and measures observed in visual projections. It is not a full column inventory because complete model metadata was not extracted as text.

| Table | Field | Observable functional description |
|---|---|---|
| Dim_Produtos | Categoria | Product category used in a slicer and charts |
| Dim_Produtos | Nome_Produto | Product name used in product visuals |
| Dim_Produtos | Marca | Brand displayed in the product table |
| Dim_Produtos | Custo_Unitario_USD | Catalog unit cost in USD displayed in the table |
| Dim_Produtos | Preco_Unitario_USD | Catalog unit price in USD displayed in the table |
| Dim_Clientes | Nome_Cliente | Customer name used in a customer visual |
| Dim_Clientes | Pais | Customer country used in a visual |
| Dim_Lojas | Pais | Store country used in a filter and market visual |
| Dim_Lojas | Estado | State used in a slicer |
| Dim_Calendario | Ano | Year used in a slicer |
| Dim_Calendario | Mes | Month used in a slicer |
| Dim_Calendario | Inicio_Mes | Month-start date used in a time series |

## Measures referenced by visuals

Pedidos, Unidades Vendidas, Clientes Atendidos, Receita Estimada USD, Margem Estimada USD, Margem Estimada %, Receita Estimada por Cliente, Pedidos por Cliente, Lojas com Vendas, Pedidos por Loja, and Receita Estimada Lojas USD.

Some native and display names differ. Formulas, aggregation definitions, and data types require model metadata inspection. See DAX/measures.md.

## Semantic and quality details not confirmed

Key definitions, source currency, fact grain, null handling, uniqueness, valid value ranges, and referential integrity were not established. Catalog price and cost fields must not be treated as transaction-level billed amounts without validating the business logic.
