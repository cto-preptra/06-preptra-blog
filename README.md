# Preptra Blog

Each release has one stable folder named YYYY-MM-DD-title. The date and title slug match the approved release. [Hello World](2026-12-29-hello-world/) is a Dev sample.

| File | Purpose |
| --- | --- |
| text/metadata.json | Slug, distribution, localized titles, descriptions and categories |
| text/en.md | English article |
| text/hi.md | Hindi article |
| video/youtube.json | Published YouTube videos |
| reels/instagram.json | Published Instagram reels |

Use paragraphs, ## and ### headings, and > quotations. The site renders the text as escaped Markdown. Both media files are arrays of objects with lang, title and url. Use en or hi and the canonical HTTPS YouTube watch URL or Instagram reel URL. An empty array means there is no media to display.

Every file here is public. Only commit reviewed text and published links. Keep raw media, scripts, private sources and credentials out of this repository.

The website builds the blog listing and article pages from reviewed revisions. A dev release is excluded from the production site. A production release is eligible for both environments. A commit alone does not publish to the website.
