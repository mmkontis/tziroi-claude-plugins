# Tziroi.gr

Look up a Greek company by name, business VAT number, GEMI number or domain. Compare reviewed turnover and net profit from its separate annual accounts. Follow a source link to check a figure in the filing.

## Try it in Claude Code

Add the Tziroi.gr marketplace and install the plugin in Claude Code.

```text
/plugin marketplace add mmkontis/tziroi-claude-plugins
/plugin install tziroi@tziroi-gr
```

Run `/tziroi:company-research` with a question, or ask directly.

1. Compare 2024 and 2025 net profit for GEMI 272801000. Link to the report.
2. Βρες τις τρεις πιο πρόσφατες οικονομικές δημοσιεύσεις για τον αριθμό ΓΕΜΗ 140091201000.
3. Which companies lead the reviewed Tziroi sample in 2025?

The ranking covers reviewed standalone turnover above €10 million in 2025. Some companies have no reviewed accounts or indexed documents. Check the record date and any stale data warning.

## Data and access

The plugin connects to the read-only [Tziroi.gr](https://tziroi.gr) service operated by Humanlike AI. Try five distinct lookups per day. The allowance resets at midnight in Athens. For more, use the free sign-in link returned by the connector. Enter your email and code only on tziroi.gr. Use only public business identifiers in searches.

The skill sends lookup fields to Tziroi.gr. Tziroi may query GEMI to refresh records. Cloudflare hosts the service. Public records can include personal names and addresses. Tziroi retains registry records, filings, search digests and result identifiers for reuse. The operational history covers 30 days. See the privacy policy for details and deletion requests.

[Support](https://tziroi.gr/plugin/support?lang=en) · [Privacy](https://tziroi.gr/plugin/privacy?lang=en) · [Terms](https://tziroi.gr/plugin/terms?lang=en)

Registry data from [GEMI Open Data](https://opendata.businessportal.gr/), Central GEMI Service, Union of Hellenic Chambers. [ODC-BY-1.0](https://opendata.businessportal.gr/license/).
