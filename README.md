![Not A Father's Day — Website](images/site.png)

# Not A Father's Day

An independent preservation of the **Not A Father's Day** website, captured by the Internet Archive on September 23, 2022.

**Click <a href="https://adevnameddell.github.io/notafathersday.com/" target="_blank" rel="noopener noreferrer">here</a> to see the site online**

This project preserves the recovered static website files and their original presentation. The original page structure, content, stylesheets, scripts, images, and postcard pages have been retained. The only visible addition to the homepage is the preservation notice at the bottom.

## Project files

- `index.html` — Main Not A Father's Day page
- `splash_card1.htm` through `splash_card4.htm` — Original postcard pages
- `css/` — Recovered original stylesheets
- `js/` — Recovered original JavaScript files
- `images/` — Recovered logos, artwork, postcard images, and other image assets
- `favicon.ico` — Recovered site icon
- `preservation/original-extraction/` — Original extracted files, including alternate captured URL variants and the external-host copy
- `preservation/archive-records/` — Wayback inventory, URL map, sitemap, and missing-resource report

## Or Run locally

No build tools, package manager, or framework is required. Use Python's built-in HTTP server from the project directory:

```bash
python -m http.server 8000
```

Then open <http://localhost:8000>.

Using a local server is recommended because the postcard pages and their images use relative paths.

## Preservation and ownership notice

This is an independent, unofficial preservation project created for historical, archival, and educational purposes. It is not affiliated with, endorsed by, or sponsored by the original website's creators, operators, or rights holders.

**Not A Father's Day**, the original website, and all associated names, text, artwork, photographs, logos, designs, and other materials remain the property of their respective owners. No ownership of, or claim to, those materials is made by this project. The reconstructed website documents the historical presentation of the archived site and does not imply permission, endorsement, or transfer of rights.

If a rights holder has a concern about material included in this preservation project, please contact the project maintainer.

## Preservation notes

- The homepage and four postcard pages were recovered from the supplied Wayback Machine extraction.
- The original CSS and JavaScript files are retained without redesigning or rewriting them.
- The extracted archive contained duplicate URL variants and a duplicate external-host copy. These are retained under `preservation/original-extraction/` rather than exposed as additional main-site pages.
- Wayback cache files were excluded because they are downloader working data, not website content.
- The extraction's `missing-resources.json` is retained in `preservation/archive-records/`. Some original site-wide Fox Shop assets and external resources were not included in the supplied extraction. Their absence may affect portions of the original styling or legacy functionality; they have not been fabricated or replaced.
- The archive does not establish that every original server-side feature, remote service, or dynamic function can be reproduced locally.
