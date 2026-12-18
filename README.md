# Website scraper test sites

Six fictional SP websites for testing signup scraping (`setup_wizard_website_profile_extraction`). The scraper fills six fields: phone, company name, address, industry, social URLs, logo. `answer-key.json` lists what each site should return, what's acceptable as a lower suggestion, and traps that must not come back.

| Site | What it tests |
|---|---|
| `northfield-yard-co/` | Happy path. JSON-LD, PNG logo, tel: links, footer socials. Pet waste / mowing / snow. |
| `greenline-lawn/` | Google-ad quote landing page. Inline SVG logo only, dotted phone with no tel: link, service area but no address. |
| `sparkle-cleaning/` | Client-rendered. Raw HTML is empty; content loads from `data.json` after 1.5s. Logo only in CSS. |
| `summit-heating-plumbing/` | Emergency, call-tracking, main and fax numbers; two locations; dealer badge and web-agency logo/socials as decoys. |
| `bobs-handyman/` | Old site-builder page. `<title>Home</title>`, no logo, stock photo, no structured data, Facebook share link. |
| `maple-and-thyme/` | Food blog. Should hit the "not a service business" state. |

## Run locally

```bash
cd test-sites && python3 -m http.server 8765
```

Then point the scraper at `http://localhost:8765/<site>/`. A backend scraper with SSRF guards will likely refuse localhost, so for a real end-to-end test the sites need a public URL.
