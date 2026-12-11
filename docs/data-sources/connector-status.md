# Connector Status

What has and has not been checked for the connectors that ship inside Dango, as of 1.0.15.

---

## What "Checked" Means Here

For 1.0.15, a set of automated tests loads **made-up data shaped like each vendor's API** through real dlt into DuckDB. It checks that declared primary keys exist and are filled, that loading the same records again does not duplicate them, and that a changed record updates in place.

These tests do **not** call the vendor's live service. A connector can pass them and still fail against a real account, for example because of permissions, rate limits or a change in the vendor's API. Please [report problems](https://github.com/getdango/dango/issues).

---

## Key Handling by Connector

| Connector | Status for 1.0.15 |
|-----------|-------------------|
| Airtable, Slack, Freshdesk | Checked with made-up data |
| GitHub | Checked for repository events. Reactions and stargazers declare no primary key |
| Matomo | Checked for visits and visitors. Reports declare no primary key |
| Google Analytics (GA4), Google Ads | Checked with stand-ins for the vendor libraries |
| Facebook Ads | Checked with stand-ins; lead loading is not exercised. Breakdowns and report levels other than the setup wizard's defaults are unverified |
| Chess.com, Jira, Mux, Strapi, Salesforce, Kafka | Not checked: no primary key declared |
| Google Sheets, HubSpot, Notion, Personio, Pipedrive, Shopify, Stripe, Workable, Zendesk | Not checked by these tests |
| Email Inbox (IMAP), Amazon Kinesis, MongoDB, Asana | Not checked by these tests |

PostgreSQL, MySQL, REST API and cloud file storage use dlt's own built-in sources, and local files use Dango's own loader; they are outside this table.

---

## Things to Know

- **Airtable:** field names that differ only in case, spaces or punctuation become the same column, `fields__<name>`. Only the last value is kept, and the sync logs a warning. Rename one of the fields in Airtable.
- **Several connectors** are not offered in the setup wizard and need manual configuration. See the [Source Catalog](source-catalog.md).

---

## Related Pages

- [Source Catalog](source-catalog.md)
- [Custom Sources](custom-sources.md)
- [Limitations & Known Issues](../reference/limitations.md)
