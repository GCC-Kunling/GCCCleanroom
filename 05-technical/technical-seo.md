# GCC Cleanroom Technical SEO and URL Governance

**Version:** 1.0 | **Date:** 2026-12-21

## Crawl and index
Keep important public pages accessible. Robots.txt controls crawling, not access security. Use noindex when a page should remain accessible but not appear in search. Do not block resources needed to render important pages. XML sitemaps should contain canonical, indexable URLs returning successful responses.

## Canonical and redirects
Use absolute HTTPS canonicals pointing to the preferred indexable URL. Use one-hop 301 redirects for permanent moves with relevant replacements. Avoid chains, loops and unrelated homepage redirects. Use 404/410 for removed content without an appropriate replacement. Update internal links to final URLs.

## URL conventions
Prefer stable, readable, lowercase URLs with hyphens. Avoid unnecessary parameter, date or taxonomy changes. Do not change URLs merely to add keywords.

## Performance
Review Core Web Vitals and practical mobile usability, image weight, layout stability and server response. Size and compress images appropriately. Lazy-load below-the-fold media where suitable without delaying the main visual/LCP image.

## Structured data
Schema must match visible page content and be validated after template/plugin changes. Never add unsupported claims.

## WordPress release checklist
Confirm environment and domain; HTTPS and canonical host; status codes; titles/meta/headings; indexability; sitemap and robots; internal/media URLs; forms and enquiry delivery; mobile layout and performance. Inspect representative URLs in GSC after release.

## Migration ledger
For each changed URL record old URL, destination/removal reason, status code, historical clicks/impressions and known backlinks, implementation date and test result. Do not apply blanket 410 rules to a URL group without assessing history, business value and relevant replacements.
