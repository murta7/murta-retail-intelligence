# Project Architecture

## Components

1. Dashboard/MURTA_Retail_Intelligence.pbix: intact copy of the audited Power BI report.
2. Embedded semantic model: six tables, five displayed relationships, and 21 measures reported by Power BI.
3. Report layer: four pages with slicers, cards, charts, map visuals, images, shapes, and page navigation.
4. Documentation/: model, business rules, architecture, partial data dictionary, and technical limitations.
5. DAX/: measure names referenced by visuals and validation status.
6. Screenshots/: placeholders for genuine screenshots exported from Power BI Desktop.
7. Assets/: notes on the MURTA identity and embedded resources.

## Observed conceptual model

Dim_Produtos, Dim_Lojas, Dim_Clientes, and Dim_Calendario connect to Fato_Vendas. Two relationships are displayed between Fato_Vendas and Dim_Calendario. Fato_Taxas_Cambio exists in the model, but no relationship to it was visible among the five displayed relationships.

This is a diagram-level summary. Relationship keys, active status, filter direction, and the use of exchange rates remain unverified.

## Report pages

- Overview (Visão Geral): cards for orders, estimated revenue, customers served, and estimated margin; monthly order trend; units and estimated revenue by category; category, month, year, and country slicers.
- Products (Produtos): product/category visuals and a table of catalog attributes and measures.
- Customers (Clientes): customer-related measures, country distribution, and monthly customer trend.
- Stores & Markets (Lojas e Mercados): country, state, and year slicers; store/market measures; geographic distribution visual.

Page descriptions are based on titles and visual projections in the report definition. They do not validate the calculations.

## Refresh and execution

The audit did not refresh the model. Source connectors, query locations, credentials, and refresh dependencies were not confirmed. Open the PBIX in Power BI Desktop to inspect source settings before attempting refresh on another machine.
