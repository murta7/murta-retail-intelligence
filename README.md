# MURTA Retail Intelligence

A Power BI portfolio project exploring sales, products, customers, stores, and markets for a fictional global electronics retailer. The report contains four pages and a dimensional model centered on sales.

> **Metric caution:** Revenue and margin measures are explicitly labeled as estimates in the report. Catalog prices and costs are not confirmed transaction-level amounts and must not be presented as actual billed revenue or realized margin.

## Project Overview

This repository contains the Power BI report and technical documentation for a retail analytics project. It demonstrates dimensional modeling, interactive report design, DAX measure usage, and a documented Power Query/model audit boundary.

## Business Problem

Retail performance spans products, customers, geography, and time. This report organizes those perspectives so a reader can explore the project’s modeled indicators by category, month, year, country, product, customer, and store-market context.

## Project Objectives

- Present an interactive, multi-page Power BI report.
- Organize sales analysis around product, customer, store, and calendar dimensions.
- Document measure names, model structure, business assumptions, and technical limitations.
- Distinguish estimated catalog-based metrics from actual transaction amounts.

## Technologies Used

- Microsoft Power BI Desktop: report authoring and semantic model.
- DAX: 21 measures are reported by the Power BI model; only measures referenced by report visuals are inventoried here.
- Power Query: the report includes a calculated calendar table, but the M query steps could not be extracted in this audit.
- Git: local source control and repository preparation.

## Dashboard Pages

| Page | Observed content |
|---|---|
| Overview (Visão Geral) | KPI cards; monthly order trend; units and estimated revenue by product category; category, month, year, and country slicers |
| Products (Produtos) | Product and category visuals, catalog attributes, and estimated sales/margin measures |
| Customers (Clientes) | Customer measures, country distribution, and monthly customer trend |
| Stores & Markets (Lojas e Mercados) | Country/state/year slicers, store-market measures, and geographic distribution visual |

Page content is summarized from report definitions and visible Power BI visuals. It does not validate the formulas behind the measures.

## Key Performance Indicators

The report references measures named Orders (Pedidos), Units Sold (Unidades Vendidas), Customers Served (Clientes Atendidos), Estimated Revenue USD, Estimated Margin USD, Estimated Margin %, Estimated Revenue per Customer, Orders per Customer, Stores with Sales, Orders per Store, and Estimated Store Revenue USD.

These measure names and visual placements were identified. Their original DAX expressions and execution were not validated. No performance results or business conclusions are asserted.

## Data Model

The model contains six tables: Fato_Vendas, Dim_Produtos, Dim_Clientes, Dim_Lojas, Dim_Calendario, and Fato_Taxas_Cambio. Five many-to-one relationships are shown from Fato_Vendas to product, store, customer, and calendar dimensions, including two relationships to Dim_Calendario. Relationship columns, active status, and filter direction were not confirmed. Fato_Taxas_Cambio is present, but its relationship and use in measures were not verified.

See [Data Model](Documentation/data-model.md), [Project Architecture](Documentation/project-architecture.md), and the partial [Data Dictionary](Documentation/data-dictionary.md).

## Data Preparation

The model identifies Dim_Calendario as a calculated table and the report uses month, year, and month-start fields. The PBIX package did not expose the complete Power Query M scripts in readable form. Specific source connectors, transformations, type changes, and refresh behavior are therefore undocumented rather than inferred.

## DAX Measures

The Power BI model reports 21 measures. The report definitions expose 11 measure labels used by visuals. No original formula was recovered, so this repository does not reproduce or rewrite DAX. Measure descriptions are functional readings of display names only.

See [DAX measure inventory](DAX/measures.md) and [Technical Limitations](Documentation/technical-limitations.md).

## Business Rules

- The dataset is the fictional Global Electronics Retailer dataset listed by Maven Analytics.
- StoreKey = 0 as the Online channel is a project hypothesis and was not confirmed from model expressions or row-level data.
- Catalog-price/cost-based revenue and margin are estimates, not confirmed billed amounts.
- Any currency conversion must match currency, applicable date, and conversion direction. The model’s implementation was not validated.
- No rankings, growth rates, or business findings are claimed.

See [Business Rules](Documentation/business-rules.md).

## Data Source

Maven Analytics identifies the Global Electronics Retailer dataset as a fictional retailer dataset, lists Microsoft as the source, and labels the dataset Public Domain: [Maven Analytics — Global Electronics Retailer](https://mavenanalytics.io/data-playground/global-electronics-retailer). The source listing does not by itself establish the provenance of this exact local PBIX or rights to MURTA branding and embedded visual assets.

## Technical Limitations

The PBIX package includes the report definitions and a binary semantic model. Text-readable package members were checked for common credential, secret, connection-string, and local-path patterns; no matches were found. No separate Connections or DataMashup entry was present in the package inventory. The binary DataModel and SecurityBindings were not decoded as full semantic metadata, so this is not proof that every embedded field or binding is free of private material.

The original DAX, full model relationship metadata, Power Query M steps, data source configuration, and refresh dependencies were not validated. The repository contains the PBIX and its embedded fictional dataset. The source dataset’s Public Domain designation does not grant rights to every logo, image, theme, or other asset in the report.

## Project Screenshots

### Overview (Visão Geral)

![MURTA Retail Intelligence — Overview dashboard page](Screenshots/overview/overview.png)

### Products (Produtos)

![MURTA Retail Intelligence — Products dashboard page](Screenshots/products/products.png)

### Customers (Clientes)

![MURTA Retail Intelligence — Customers dashboard page](Screenshots/customers/customers.png)

### Stores & Markets (Lojas e Mercados)

![MURTA Retail Intelligence — Stores and Markets dashboard page](Screenshots/stores-markets/stores-markets.png)
## Repository Structure

- Dashboard: Power BI report.
- Documentation: model, business rules, architecture, dictionary, and limitations.
- DAX: measure inventory and validation status.
- Assets: notes on embedded brand and visual resources.
- Screenshots: folders reserved for real report captures.

No LICENSE file is included because rights to the MURTA logo and embedded third-party visual assets have not been confirmed.
