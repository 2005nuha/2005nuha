# Automation Lab

A selection of n8n workflow projects demonstrating data integration, transformation, and rule-based automation.

| Workflow | Nodes | Main integrations | Portfolio file |
| --- | ---: | --- | --- |
| Applicant Screening & Ranking | 40 | Google Sheets, Gmail | [Architecture blueprint](applicant-screening.blueprint.json) |
| Medicine Price Comparison | 14 | Google Sheets, JavaScript | [Redacted n8n template](medicine-price-comparison.template.json) |
| Telegram News Bot | 10 | HTTP, HTML extraction, Telegram, data tables | [Redacted n8n template](telegram-news-bot.template.json) |

## Applicant Screening & Ranking

A rule-based prototype for evaluating eligibility, organizing applicant scores, sorting records, and supporting review. The workflow uses switches, conditional branches, merges, batch processing, and spreadsheet operations. Human review is important before any consequential selection decision.

## Medicine Price Comparison

A workflow that consolidates supplier listings, normalizes fields, combines records, compares prices using code nodes, and writes results to spreadsheets. This is a data-processing project, not medical advice.

## Telegram News Bot

A workflow that retrieves web content via HTTP, extracts HTML data, filters and transforms entries, uses data tables, and sends updates through Telegram.

## Using the public templates

The two `.template.json` files are redacted n8n exports. They are inactive and have not been execution-tested after redaction. Import into a test instance, replace every `REPLACE_WITH_...` placeholder, configure your own authorized credentials and test with sample data before running. The Telegram template also requires a public source for which you have permission to reuse content; keep appropriate source attribution. The medicine workflow is a catalog-processing example, not guidance on medication selection.

The applicant `.blueprint.json` is non-executable architecture data, not an n8n import. The original selection criteria, personal data mappings and account settings were omitted intentionally.

The original files remain private and unchanged. No original account credentials or private records are included in these portfolio versions.
