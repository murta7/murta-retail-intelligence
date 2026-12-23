# DAX Measures

## Extraction and validation status

Power BI reports 21 measures in the model. Report definitions expose 11 measure labels referenced by visuals. The binary model did not reveal the original expressions as text, so no formula is reproduced or reconstructed here.

- Measure count reported by Power BI: 21.
- Names/labels identified from report visual projections: 11, listed below.
- Original formulas extracted: 0.
- Formula execution validated: 0.

## Measures identified from visuals

| Identified name/label | Functional reading of the label | Observed context | Formula and validation |
|---|---|---|---|
| Pedidos | Order count | KPI card and monthly trend | Not extracted; not validated |
| Unidades Vendidas | Units recorded in sales | Category bars and tooltip | Not extracted; not validated |
| Clientes Atendidos | Customers considered served | KPI card and country/month visuals | Not extracted; not validated |
| Receita Estimada USD | Estimated revenue in USD | KPI card and category, product, customer visuals | Not extracted; not validated |
| Margem Estimada USD | Estimated margin in USD | Product visual | Not extracted; not validated |
| Margem Estimada % | Estimated margin percentage | KPI card | Not extracted; not validated |
| Receita Estimada por Cliente | Estimated revenue in customer context | Customer visual | Not extracted; not validated |
| Pedidos por Cliente | Orders in customer context | Customer visual | Not extracted; not validated |
| Lojas com Vendas | Stores associated with sales | Store indicator | Not extracted; not validated |
| Pedidos por Loja | Orders in store context | Store visual | Not extracted; not validated |
| Receita Estimada Lojas USD | Estimated revenue in store context | Market visual | Not extracted; not validated |

These are display names or report-query labels and may differ from native model names. The remaining measures were not enumerated from text-readable metadata.

## Caveats

The word “estimated” is retained because it appears in report labels. Catalog price and cost are not confirmed as actual amounts billed or realized. Currency, date, rate direction, StoreKey = 0, and filter-context behavior remain untested. See Documentation/business-rules.md.
