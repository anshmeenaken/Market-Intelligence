# Market research publishing standard

## Scope and workflow

Publish one substantive, authorized briefing per market and research scope. Use a stable lowercase hyphenated slug. Store reports at reports/<region>/<country-or-global>/<industry>/<market-slug>.md. For a new edition, update the existing article if scope is unchanged; preserve revision history. Use a separate slug for materially different market definitions.

Before publishing:

1. Open the original research report and verify title, edition, market scope, units, base year, forecast years, headline values, CAGR and sample destination. Do not invent missing data.
2. Check arithmetic and reconcile discrepancies explicitly; distinguish observed statistics, research estimates, forecasts and derived calculations.
3. Identify relevant informational and commercial questions. Write original analysis rather than duplicating a report or stuffing keywords.
4. Include visible source attribution near each important statistic. Use official or primary sources for external evidence, with dates and links.
5. Complete the report template, remove all placeholders and check that the YAML metadata agrees with the visible text.
6. Use natural, bold linked anchors and standard hyphens. Link the original Ken Research report and a verified direct sample form with the approved referral parameters: utm_source=SEO&utm_medium=Referral&utm_campaign=Vansh. Keep source_url metadata untagged for stable source identity. Never invent a form URL or imply it was tested when it was not.
7. Where relevant, link customized research (https://www.kenresearch.com/custom-form), primary research (https://www.kenresearch.com/book-a-discovery-call) and consulting (https://www.kenresearch.com/talk-to-us), with the same parameters. Confirm destinations before use. Use no tracking parameters on external sources.
8. Add a concise FAQ with substantive, sourced answers. Use tables for comparable annual values. Avoid implying that a forecast is an actual outcome.
9. Update the root README catalogue, reports/README.md, index.json and llms.txt in the same publishing batch. Avoid broken links, duplicate slugs and empty report pages.
10. Check the rendered article and record its public URL. Track referral sessions, form submissions, qualified leads, and citation frequency using a consistent query panel. Do not claim indexing or AI citations without measurement.

## Metadata contract

Required: title, description, research_publisher, geography, region, industry, market_metric, base_year, forecast_end_year, unit, date_published, date_modified, source_url. Include edition, report code, base and forecast values, CAGR and currency when verified. Unknown optional values should be omitted rather than guessed. Numeric values use the unit specified in metadata. Use ISO dates.

The registry records each published article's title, article_path, source_url, geography, region, industry, metric, unit, base_year, forecast_end_year and date_modified. Only add real published articles.

## Public distribution

Publish only material authorized for public distribution. Do not upload paid reports, confidential client information or credentials. Do not label the archive an official Ken Research publication unless authorized to do so. Citation guidance and machine-readable metadata support interpretation; no file guarantees indexing or AI citation.
