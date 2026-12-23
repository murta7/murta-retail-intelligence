# Business Rules and Caveats

## Dataset context

The project uses the Global Electronics Retailer dataset listed by Maven Analytics. The source describes a fictional retailer, lists Microsoft as the source, and labels the dataset Public Domain. This context supports treating the dataset records as fictional/public-domain sample data. It does not verify that the exact local PBIX was downloaded from that source, or establish rights to the MURTA identity and every embedded visual resource.

## Rules and validation status

| Rule or hypothesis | Status in this audit | Documentation treatment |
|---|---|---|
| Dataset is Global Electronics Retailer from Maven Analytics | The dataset name and source listing are documented; the PBIX itself does not prove its provenance | Cite the source and avoid asserting a chain of custody for this exact PBIX |
| Model includes sales, customers, products, stores, calendar, and exchange-rate tables | Six corresponding table names/roles were observed in Power BI | See data-model.md; existence of the exchange table does not prove its use |
| StoreKey = 0 means Online | Not confirmed from decoded data or expressions | Keep as a hypothesis; do not count it as a physical store without verification |
| Revenue and margin use catalog price and cost | The report labels revenue and margin as estimated; original expressions were unavailable | Describe them as estimates, not actual billed revenue or realized margin |
| Currency conversion aligns currency, date, and direction | Not validated | Confirm source currency, applicable rate date, and whether the rate is local currency per USD or USD per local currency before interpreting converted amounts |

## Indicators

The report references measures named Pedidos, Unidades Vendidas, Clientes Atendidos, Receita Estimada USD, Margem Estimada USD, Margem Estimada %, Receita Estimada por Cliente, Pedidos por Cliente, Lojas com Vendas, Pedidos por Loja, and Receita Estimada Lojas USD. Names and visual placements were observed. Original DAX expressions and behavior under varying filter contexts were not validated.

## Rankings and results

Visuals include titles such as Top 10 Products and Top 10 Customers. These titles describe report configuration; they are not presented here as verified ranking results. No growth rates, rankings, or business conclusions are asserted.
