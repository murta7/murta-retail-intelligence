# Technical Limitations

## Observed

- The PBIX is a Power BI package containing report definitions and a binary semantic model.
- Four report pages, six model tables, five displayed relationships, and 21 measures reported by the Power BI model were observed.
- Visual field and measure references, titles, slicers, resource names, and page navigation were inspected.
- The package contains a binary DataModel and SecurityBindings member. No separate Connections or DataMashup member was found in the package inventory.
- The report includes an embedded fictional dataset and registered image/theme resources.

## Not validated

- Original DAX formulas for all 21 measures and the calculated calendar table.
- Measure execution across all data and filter contexts.
- Complete Power Query M expressions, preparation steps, type conversions, or query folding behavior.
- Source connectors, credentials, refresh paths, and external dependencies.
- Relationship columns, exact key uniqueness, referential integrity, filter direction, and active/inactive status.
- Currency conversion logic, including currency/date alignment and rate direction.
- Row-level interpretation of StoreKey = 0.
- Ownership or redistribution rights for the MURTA logo and embedded third-party visual resources.

## Security inspection boundary

Text-readable package members were searched for common credential, token, password, connection-string, UNC-path, and local-user-path patterns. No matching strings were found in those readable members. The package inventory did not expose separate connection or Power Query mashup members.

The binary DataModel and SecurityBindings were not decoded into a full semantic metadata report. A string-pattern scan of text-readable package members cannot prove that binary contents or embedded data contain no sensitive material. The dataset is documented by its source as fictional and Public Domain, but that does not establish rights for logos, images, themes, or other third-party material.

The original PBIX was not edited. No query was applied to the model. The copy in Dashboard has the same SHA-256 as the original.

## Interpretation

Treat the measures as identified but not validated. Do not present rendered values as audited findings or make conclusions from the Top-labelled visuals. Update this document if read-only model metadata, DAX formulas, or Power Query expressions are later extracted and reviewed.
