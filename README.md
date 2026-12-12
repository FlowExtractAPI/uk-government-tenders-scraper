**[UK Tenders Scraper](https://apify.com/dz_omar/uk-government-tenders-scraper?fpr=smcx63)** collects **UK government tenders, contract notices and contract awards** from both official services, **Find a Tender** and **Contracts Finder**, in one run, with duplicates removed. Search by **keywords, CPV code, contract value, region, postcode, buyer, procurement stage, notice status, notice type and published, closing or awarded dates**, or paste notice links. Each notice comes back as clean, structured data: **buyer and contact, title, description, value, deadline, CPV codes, procedure, status, documents and links, and the award winners**.

It is built for **suppliers and bid teams** looking for new opportunities, **bid writers and consultancies** watching their clients' markets, **sales teams** who want to know who just won a public contract, and **analysts and journalists** tracking UK public spending.

## What does UK Tenders Scraper do?

- 🇬🇧 **Both official services in one run**: Find a Tender (all higher-value and Procurement Act notices) and Contracts Finder (England's lower-value opportunities and awards), merged into one table, a notice published on both delivered once
- 🔎 **Every filter of both search forms**: keywords with the sites' own syntax, procurement stage, notice status, notice type (UK1 to UK17), CPV codes, regions, postcode and distance, value range, published, closing and awarded dates, suitable for SMEs or VCSEs, plus buyer names
- 🏆 **Award winners**: supplier name, address, Companies House or PPON number, size and awarded value on every award and contract notice
- 📑 **Full notices**: buyer contact (name, e-mail, phone, website), procedure, contract start and end, lots, documents and links, and the complete official record as published
- 📅 **Any period**: "the last 7 days" works as a plain phrase, so a daily or weekly schedule gives you each new batch of notices; Contracts Finder searches past its 1,000-result limit are split automatically

Running it on Apify also gives you **API access**, **scheduling**, **integrations** with Make, Zapier, n8n, Google Sheets and webhooks, and exports to **JSON, CSV and Excel**.

### What data can you extract from Find a Tender and Contracts Finder?

| Group | Fields |
|---|---|
| 🆔 Notice | source, notice ID, Contracts Finder reference, OCDS ID, link to the notice page, title, description |
| 🧭 Stage and status | procurement stage (pipeline, planning, tender, award, contract, termination), notice type (e.g. UK4 Tender notice), status (open, closed, awarded, withdrawn) |
| 🏛️ Buyer | name, organisation ID, address, region, postcode, contact name, e-mail, telephone, website |
| 📅 Dates | published date, closing date (deadline), awarded date, contract start and end |
| 💷 Value | lowest and highest value (excluding VAT where given), awarded value, currency |
| 🏭 Classification | CPV codes with descriptions, regions, NUTS codes, postcode, procedure, suitable for SMEs / VCSEs |
| 🏆 Awards | supplier name, ID (Companies House / PPON), address, size, value, value including VAT, award date, status, lots |
| 📎 Documents | title, link, type, notice type, published date |
| 🗂️ Official record | the complete notice exactly as the service publishes it (OCDS release or Contracts Finder notice) |

### Why use UK Tenders Scraper on Apify?

The two services publish different notices. Above-threshold and Procurement Act notices are on Find a Tender, many lower-value English opportunities only on Contracts Finder, and some on both. Their search pages keep filters in the browser and stop at 1,000 results. This Actor runs one search across both, applies the same filters to each, removes the notices that appear twice and delivers everything as one dataset you can schedule, export or feed into your CRM.

## How to scrape UK government tenders

1. Click **Try** to open the Actor in Apify Console (or add it to your account).
2. Enter **Keywords** (for example `cleaning`, `"facilities management"` or `software+licence`) and pick the **Procurement stage** you want (for example *Tender* for open opportunities, *Award* for who won).
3. Narrow with **CPV codes** (for example `90910000` for cleaning, `72` for every IT service), **Regions**, a **Postcode** with a distance, **Buyer names**, a **Minimum / maximum value**, the **Notice status** or the **Notice type**.
4. Set **Published from** (a date, or words such as `7 days` or `1 month`) and, if you like, **Closing** or **Awarded** date ranges.
5. Choose the **Sources** (both by default), set **Maximum notices** and click **Start**.
6. Download the results from the **Output** tab as JSON, CSV or Excel, or fetch them over the API.

> 💡 Keywords work like on both sites: a space means any of the words, `+` means all of them, quotes mean the exact phrase. Leave a filter empty to ignore it. To read particular notices, paste their links in **Notice URLs** instead.

## How much does it cost to scrape UK tenders?

This Actor uses **pay-per-event** pricing: you pay for notices delivered, not for compute time.

| Event | FREE | BRONZE | SILVER | GOLD |
|---|---|---|---|---|
| Run start (per GB of memory; the default counts as one) | $0.003 | $0.0025 | $0.002 | $0.002 |
| Notice found (one tender, contract notice or award with all its fields) | $0.002 | $0.0018 | $0.0016 | $0.0014 |

**Example costs on the FREE plan:**

- 100 new cleaning tenders this week: $0.003 + 100 × $0.002 = **$0.203**
- 1,000 contract awards in your sector: $0.003 + 1,000 × $0.002 = **$2.003**
- 10,000 notices for a market study: about **$20.00**

A notice found on both services is charged once. Information rows (a note about your search, a service that did not answer) are never charged. Set **Max cost per run** in the run options and the Actor stops cleanly at that budget.

## Input and output examples

### Input

```json
{
    "keywords": "cleaning",
    "stages": ["tender", "award"],
    "cpvCodes": ["90910000"],
    "regions": ["London", "South East"],
    "minValue": 50000,
    "publishedFrom": "7 days",
    "maxResults": 200
}
```

| Input | What it does |
|---|---|
| `"stages": ["tender"]`, `"statuses": ["open"]`, `"publishedFrom": "1 day"` | Every open opportunity published since yesterday, on both services |
| `"stages": ["award"]`, `"cpvCodes": ["72"]`, `"publishedFrom": "1 month"` | IT contracts awarded in the last month, with the winning suppliers |
| `"buyerNames": ["NHS England", "Leeds City Council"]` | Everything those buyers published in the last 30 days |
| `"postcode": "M1 1AE"`, `"postcodeDistanceMiles": 25`, `"suitableForSme": true` | Contracts Finder opportunities near Manchester marked suitable for SMEs |
| `"closingFrom": "2027-01-01"`, `"closingTo": "2027-01-31"` | Tenders closing in January |
| `"noticeUrls": ["https://www.find-tender.service.gov.uk/Notice/117794-2026"]` | Just that notice, in full |

### Output

One record per notice. Two real records from the same run, shortened (descriptions cut, the official record left out, the contact name replaced):

```json
[
    {
        "type": "procurement_notice",
        "source": "find-a-tender",
        "noticeId": "117794-2026",
        "ocid": "ocds-h6vhtk-06e9aa",
        "url": "https://www.find-tender.service.gov.uk/Notice/117794-2026",
        "title": "Cleaning Services South Area -YMCA St Paul’s Group",
        "description": "YMCA St Paul’s Group (South Area) require a contractor for the following requirements; ...",
        "stage": "award",
        "noticeType": "UK6",
        "noticeTypeLabel": "Contract award notice",
        "status": "awarded",
        "buyer": {
            "name": "YMCA St Paul's Group",
            "id": "PRRT-7576-MMBX",
            "idScheme": "GB-PPON",
            "address": "49 Victoria Road, Surbiton, KT6 4NG, United Kingdom",
            "region": "UKI63",
            "postcode": "KT6 4NG",
            "contactName": "Jane Smith",
            "email": "enquiries@ymcaspg.org",
            "telephone": null,
            "website": "https://ymcastpaulsgroup.org/"
        },
        "publishedDate": "2026-12-11T15:46:13Z",
        "closingDate": null,
        "awardedDate": "2026-12-11T00:00:00+00:00",
        "valueLow": 2043145.46,
        "valueHigh": 2043145.46,
        "awardedValue": 2043145.46,
        "currency": "GBP",
        "cpvCodes": [
            { "code": "90910000", "description": "Cleaning services" },
            { "code": "90911200", "description": "Building-cleaning services" }
        ],
        "regions": ["London"],
        "nutsCodes": ["UKI", "UKI3", "UKI6", "UKI7"],
        "procedure": "Competitive flexible procedure",
        "contractStart": "2027-04-01T00:00:00+01:00",
        "contractEnd": "2030-03-31T23:59:59+01:00",
        "documents": [
            { "title": "Contract award notice on Find a Tender", "url": "https://www.find-tender.service.gov.uk/Notice/117794-2026", "type": "awardNotice", "noticeType": "UK6", "publishedDate": "2026-12-11T15:46:13Z" }
        ],
        "awards": [
            {
                "supplierName": "CHEQUERS CONTRACT SERVICES LIMITED",
                "supplierId": "PPPD-4965-NLCQ",
                "supplierIdScheme": "GB-PPON",
                "supplierAddress": "First floor, Cedar House, Parkland Square, 750a Capability Green Luton LU1 3LU United Kingdom",
                "supplierSize": "large",
                "value": 2043145.46,
                "valueGross": 2451774.55
            }
        ]
    },
    {
        "type": "procurement_notice",
        "source": "contracts-finder",
        "noticeId": "391faed5-4417-4d64-a3c7-c1a21c3d5fab",
        "noticeIdentifier": "BIP1085868024",
        "url": "https://www.contractsfinder.service.gov.uk/Notice/391faed5-4417-4d64-a3c7-c1a21c3d5fab",
        "title": "Accommodation Cleaning - Regency Hall",
        "description": "Regency Hall is a 99 bedroom self-contained property in Cheltenham. ...",
        "stage": "tender",
        "noticeType": "Contract",
        "noticeTypeLabel": "Opportunity",
        "status": "open",
        "buyer": {
            "name": "Clearsprings Group (Ready Homes)",
            "address": "Registered office 26 Brook Road, Rayleigh, SS6 7XJ, UK",
            "postcode": "SS6 7XJ",
            "email": "crhtenders@clearsprings.co.uk"
        },
        "publishedDate": "2026-12-10T14:10:02Z",
        "closingDate": "2027-01-15T00:00:00Z",
        "currency": "GBP",
        "cpvCodes": [{ "code": "90911100", "description": "Accommodation cleaning services" }],
        "regions": ["South West"],
        "contractStart": "2027-02-22T00:00:00Z",
        "contractEnd": "2028-12-31T00:00:00Z",
        "suitableForSme": true,
        "suitableForVcse": false,
        "documents": [
            { "title": "Please follow this link to view the notice.", "url": "https://www.delta-esourcing.com/delta/respondToList.html?noticeId=1085868024", "type": "Link" }
        ],
        "awards": [],
        "_meta": { "sourceName": "Contracts Finder", "detailStatus": "ok", "scrapedAt": "2026-12-11T23:14:02.182Z" }
    }
]
```

Every row carries every field (null when the notice does not give it), so CSV and Excel columns line up. The **Notices**, **Awards and winners** and **Buyers and contacts** tabs of the Output show the flat columns most people need; `sourceRecord` holds the complete official notice. `_meta.detailStatus` is `ok` when a Contracts Finder notice was read in full, or `unavailable` when only its search summary could be read in that run (still delivered).

## Other Actors you might need

<!-- RECOMMENDED:START (generated by apify-actor-forge/tools/recommend.py; edits inside are overwritten) -->

| Actor | What it adds |
|---|---|
| **[California Business & UCC Lien Search](https://apify.com/dz_omar/california-bizfile-scraper?fpr=smcx63)** | California business entities & UCC liens: status, registered agent and filings |
| **[realestate.com.au Agents Scraper](https://apify.com/dz_omar/realestate-com-au-agents-scraper?fpr=smcx63)** | Agents & agencies by suburb or postcode: emails, phones, listing counts & median sold price |
| **[AI Scraper](https://apify.com/dz_omar/ai-lead-extractor?fpr=smcx63)** | Emails, phones, job titles & social links from any website, plus custom AI data fields |
| **[LinkedIn Jobs Scraper](https://apify.com/dz_omar/linkedin-jobs-scraper?fpr=smcx63)** | LinkedIn job postings with salary ranges, applicant counts & the recruiter who posted |
| **[Delaware Business Search](https://apify.com/dz_omar/delaware-corporations-scraper?fpr=smcx63)** | Registered Agents & Bulk Lookup |

<!-- RECOMMENDED:END -->

## Frequently asked questions

### Is it legal to scrape Find a Tender and Contracts Finder?

Both services are run by the UK government to publish public procurement notices for anyone to read, and Find a Tender publishes its data under the Open Government Licence. The Actor reads only what any visitor sees, without logging in. Notices can name contact people: you are responsible for how you use them, including UK GDPR, PECR and anti-spam rules. This is not legal advice.

### Do I need an account or API key?

No. You only need your Apify account. There are no cookies, API keys or Find a Tender / Contracts Finder accounts to set up.

### What is the difference between Find a Tender and Contracts Finder?

Find a Tender carries the UK's higher-value notices and, since the Procurement Act 2023 took effect in February 2025, every notice under the new rules (UK1 to UK17). Contracts Finder carries public opportunities and awards in England, many of them lower-value ones that never reach Find a Tender. Searching both is the only way to see the whole market; the Actor does it in one run.

### How do I get new tenders every day?

Set **Published from** to `1 day`, pick your keywords, CPV codes or regions and the **Tender** stage, and schedule the run daily in Apify Console. Connect a Google Sheet, Slack or e-mail integration to receive each batch.

### How are duplicates removed?

Some notices are published on both services. When a notice with the same title, the same buyer and the same kind (opportunity or award) appears on both within 7 days, it is delivered once. Different notices of one service are never merged.

### Why do some filters apply to only one service?

Each service publishes different information. Notice types (UK1 to UK17) exist only on Find a Tender, and the postcode search and the SME / VCSE flags only on Contracts Finder. A filter that a service cannot answer is not applied to it, and the run log says so.

### How far back can I search?

Contracts Finder goes back to February 2015 and Find a Tender to January 2021. Long periods with few filters return many notices: start with **Maximum notices** and a short period, then widen.

### Why did my run return fewer notices than I asked for?

| Situation | What you see | What to do |
|---|---|---|
| Nothing matched | The status says no notice matched | Widen the keywords, period or filters |
| One service did not answer | An information row names it; the other service's notices are delivered | Run again later |
| Your budget ran out | The status says the cost limit was reached | Raise **Max cost per run** |
| A Contracts Finder day holds more than 1,000 matching notices | An information row says how many were read | Add a keyword, stage, CPV code or region |

### Can I use it in Make, Zapier, n8n or my own code?

Yes. Start runs from the Apify API, any Apify client, Make, Zapier or n8n, or schedule them in Apify Console, and read the dataset as JSON, CSV or Excel.

### What happens if a run stops part-way?

Every notice is saved as soon as it is read and the run status says what happened. Notices already delivered are not delivered or charged again in the same run.

## Support

- 🌐 **Website:** [flowextractapi.com](https://flowextractapi.com)
- 📧 **Email:** [support@flowextractapi.com](mailto:support@flowextractapi.com)
- 💬 **GitHub:** [FlowExtractAPI](https://github.com/FlowExtractAPI)
- 💼 **LinkedIn:** [flowextract-api](https://www.linkedin.com/in/flowextract-api/)
- 🐦 **X (Twitter):** [@FlowExtractAPI](https://x.com/FlowExtractAPI)
- 📱 **Facebook:** [flowextractapi](https://www.facebook.com/flowextractapi)
- 🎵 **TikTok:** [@flowextractapi](https://www.tiktok.com/@flowextractapi)

## Legal & compliance

- **Public data only**: notices published for anyone to read on the two government services, no login, no cookies.
- **Rate limiting**: modest request rates with back-off.
- **Data protection**: no storage of personal information or unauthorized data collection.
- **Commercial use**: suitable for business intelligence and research.
- No affiliation with or endorsement by the Cabinet Office, Find a Tender or Contracts Finder is implied.

---

*UK Tenders Scraper by FlowExtract API. Turn any website into structured data.*
