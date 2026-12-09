---
layout: default
title: "Market Intelligence | Ken Research Insights"
description: "Browse market size, growth forecasts and competitive intelligence briefings across countries and industries."
---
# Market Intelligence | Ken Research Insights

Explore market research briefings covering industry forecasts, demand trends and competitive positioning. Each article links to the underlying Ken Research publication and defines its market scope and forecast period.

## Published market research

{% assign research_pages = site.pages | where_exp: "item", "item.market_metric != nil" | sort: "title" %}
{% assign regions = research_pages | map: "region" | uniq | sort %}
**{{ research_pages.size }} published market research briefings**

{% for region in regions %}
### {{ region }}

{% assign regional_pages = research_pages | where: "region", region %}
{% for report in regional_pages %}
- **[{{ report.title }}]({{ report.url | relative_url }})** - {{ report.geography }} | {{ report.industry }}
{% endfor %}
{% endfor %}

## About this archive

This public companion collection presents research summaries and commercial analysis based on linked Ken Research publications. Forecasts are estimates, not guaranteed outcomes. Cite the original research for its market figures and the individual archive article for commentary unique to this collection.

Explore **[Ken Research market intelligence](https://www.kenresearch.com/?utm_source=SEO&utm_medium=Referral&utm_campaign=Vansh)** for the original research. Each briefing includes relevant source links and research enquiry options.

## Research catalogue and sources

- [Machine-readable research catalogue]({{ "/index.json" | relative_url }})
- [Plain-text research navigation]({{ "/llms.txt" | relative_url }})
- [Original Markdown repository](https://github.com/anshmeenaken/Market-Intelligence)

This archive is maintained under the anshmeenaken GitHub account and is not the original research publisher's website.
