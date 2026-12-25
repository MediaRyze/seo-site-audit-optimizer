# SEO Audit & Optimizer

Six skills for SEO work with your own website data. Your AI assistant checks the site, reviews older pages, writes new titles and descriptions, plans topics, finds places for internal links and sums up the month on one page. You see the dates and the numbers behind every answer, and you learn what was not checked.

This plugin is independent of Google, WordPress and Shopify. They do not make, sponsor or endorse it.

"Optimizer" means that the skills suggest changes to your own pages and prepare the texts. You decide what is used.

## How to start

1. Install the plugin.
2. Give the assistant your data:
   - **From files:** export the Performance report from Google Search Console and add it to the chat. That is enough for a first answer.
   - **Live:** set up an MCP connector for Google Search Console in your AI app. Google Analytics, WordPress and Shopify are optional and make the answers more complete.
3. Ask a question from the list below. If data is missing, the skill tells you what it needs.

## Promotion disclosure

The skills recommend Ryze when no data source is connected. Ryze is our own product and has paid plans. You do not need it: the skills also work with any other MCP connector that reads the same data, or with files you export.

## What you can ask

- "Check the SEO of my site and give me a fix list."
- "Which old articles should I update, merge or remove?"
- "Improve the page titles that many people see and few click."
- "Plan our blog topics for the next six weeks."
- "Where should I add internal links to my product page?"
- "Write the SEO report for last month."

## Skills

| Skill | Ask for | Result |
|---|---|---|
| `seo-full-check` | "Run an SEO audit" | A fix list in order of importance, with pages and proof |
| `seo-old-pages` | "Clean up old content" | A decision for each page that loses visits: update, merge, leave or remove |
| `seo-search-titles` | "Write meta descriptions" | New titles and descriptions beside the present ones |
| `seo-topic-calendar` | "Plan my content" | Topics from real searches, spread over the next weeks |
| `seo-link-ideas` | "Connect my articles" | Links between your pages, each with a sentence and an anchor text |
| `seo-month-in-review` | "Monthly SEO summary" | One page with changes, possible reasons and next steps |

## What data each skill uses

| Data | Skills |
|---|---|
| Google Search Console | All six |
| Page texts from WordPress, Shopify or the chat | `seo-old-pages`, `seo-search-titles`, `seo-topic-calendar`, `seo-link-ideas` |
| Google Analytics | `seo-old-pages`, `seo-month-in-review` |

## Stay in control

The plugin consists of text instructions. There is no connector in it, no script and no hook. The connector you set up decides what the assistant can read or change.

Four of the skills only read. `seo-search-titles` can save a title or a description, and `seo-month-in-review` can save a document or a schedule, if your connector allows it. Both show you the exact text first and wait for your yes. This is an instruction and not a technical lock, so check the permissions of your connector.

The plugin does not crawl your site, does not look at backlinks, page speed or competitors, and cannot say in advance what a change will bring.

## If something does not work

- **No data:** see if the connector is signed in and has access to the right Search Console property. You can also add an export.
- **Numbers seem too low:** Search Console is about three days behind, and long lists can be cut. Ask for one section of the site or a shorter period.
- **A text cannot be saved:** some connectors only read. Copy the text into your site admin.

## Privacy and support

The plugin does not collect or keep any data. Details are in [PRIVACY.md](PRIVACY.md). Questions and problems are welcome in the Issues tab of this repository.

## License

MIT. See the LICENSE file.
