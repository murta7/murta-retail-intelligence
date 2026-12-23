# Data Model

## Observed tables

| Table | Documented role | Evidence |
|---|---|---|
| Fato_Vendas | Sales fact table | Central position in the model diagram and measures/visual references |
| Dim_Produtos | Product dimension | Category, product name, brand, catalog cost, and price appear in visuals |
| Dim_Clientes | Customer dimension | Customer name and country appear in visuals |
| Dim_Lojas | Store/market dimension | Country and state appear in slicers and visuals |
| Dim_Calendario | Calculated calendar dimension | Power BI identifies it as a calculated table; month, year, and month-start fields are used |
| Fato_Taxas_Cambio | Exchange-rate table | Table name appears in the model; its analytical use is not confirmed |

The exact grain of Fato_Vendas and the complete key definitions were not extracted.

## Relationships

Power BI displays five many-to-one relationships from Fato_Vendas: one each to Dim_Produtos, Dim_Lojas, and Dim_Clientes, and two to Dim_Calendario.

| From | To | Displayed cardinality | Active status and filter direction |
|---|---|---|---|
| Fato_Vendas | Dim_Produtos | Many-to-one | Not confirmed |
| Fato_Vendas | Dim_Lojas | Many-to-one | Not confirmed |
| Fato_Vendas | Dim_Clientes | Many-to-one | Not confirmed |
| Fato_Vendas | Dim_Calendario | Many-to-one | Not confirmed |
| Fato_Vendas | Dim_Calendario | Many-to-one | Not confirmed |

Two calendar relationships suggest multiple date roles, but the join columns and active relationship were not verified. Filter direction and bidirectional behavior were not verified either. Do not infer them from the diagram alone.

## Calendar and currency

Dim_Calendario is a calculated table. At least Ano, Mes, and Inicio_Mes are used in report visuals. The table expression was not recovered.

Fato_Taxas_Cambio is present, but no relationship to it was visible among the five displayed relationships. Its presence does not prove that the measures use it. A valid conversion rule must align currency, applicable date, and rate direction. The implementation was not audited.

## Dimensional interpretation

The observed layout is a star-like model centered on Fato_Vendas, with product, customer, store, and calendar dimensions. The description is based on names and visual usage. Full metadata is still needed to confirm keys, grain, integrity, filter propagation, and date roles.
