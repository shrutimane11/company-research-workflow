# Company Research Workflow (n8n)

Type a company name into Google Sheets and the workflow researches it and fills in the same row.

![Workflow](workflow.png)

## How it works

1. **Google Sheets Trigger** checks every minute for new rows.
2. **Filter** keeps rows that have a name and no status.
3. **search** runs a Google search through Apify.
4. **HTTP Request** reads up to 3 result pages with Apify’s Website Content Crawler (LinkedIn is skipped).
5. **Code** groups the page text by company.
6. **Gemini** extracts company and founder details, with a quoted sentence as evidence.
7. **Code** checks that the quote appears on the cited page.
8. **Update row** writes the result to the sheet.

## Setup

1. Create a Google Sheet with these columns: `company_name`, `website`, `industry`, `location`, `founder_name`, `founder_role`, `public_email`, `source_url`, `confidence`, `status`, `last_checked`.
2. Import `company-research-workflow.json` into n8n.
3. Add your own credentials:
   - Google Sheets (trigger and update nodes)
   - Header Auth for Apify (both HTTP nodes): name `Authorization`, value `Bearer <your token>`
   - Google Gemini API key
4. Select your sheet in both Google Sheets nodes.
5. Publish the workflow, then add a company name in a new row.

## Status values

| Status | Meaning |
|---|---|
| `verified` | At least one founder has a quoted sentence that appears on the cited page |
| `needs review` | A founder was extracted but the quote check failed |
| `not found` | No founder was found |

## Limitations

- `verified` does not mean the source website is reliable. Check important results by hand.
- Only the first 4,000 characters of each page are read.
- Common or ambiguous names may need an extra detail, such as industry or city.
- Company details such as industry and location are not checked against a quote.
- Only newly added rows start the workflow automatically.
- Apify limits concurrent runs, so add names a few at a time.

![Sample results](sheet.png)
