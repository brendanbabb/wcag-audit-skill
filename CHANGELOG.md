# Changelog

## December 2026

Standards and legal context
- ADA Title II compliance dates updated for DOJ's April 2026 extension (April 26, 2027 and April 26, 2028); HHS Section 504 dates updated (May 11, 2027 and May 10, 2028)
- WCAG 2.2 readiness reported separately from the WCAG 2.1 AA score; WCAG 3.0 noted as a draft
- New `references/legal-and-standards.md` with exceptions, flexibility provisions and official links

For governments
- New Mode 5, government readiness report, and `references/government-playbook.md`
- Every page scan returns a government inventory: document links, accessibility statement, sister sites, and third-party hosts for services, forms, embeds and widgets
- Owner and priority for every finding; tracking sheet columns for owner, service, vendor and target date

Audit engine
- axe-core 4.8.4 to 4.14.1, pinned, jsDelivr with cdnjs fallback; results sorted into legal, WCAG 2.2 and best-practice buckets
- New scripts: text spacing (1.4.12) and reflow at 320 px (1.4.10); focus not obscured (2.4.11) and carousel motion (2.2.2); contrast review helper; target size detail
- New manual checks: vague link text, click handlers keyboards can't reach, missing autocomplete, zoom blocking, heading skips, media count
- Fixed false positives: skip links with any target id, submit buttons counted as unlabeled fields, hidden iframes, icon fonts in the text spacing check
- Scripts must be run with an `await` prefix in current Claude in Chrome; documented, and the result is also kept on `window.__wcagAudit`
- Manual check mapping table (criterion, severity, bucket) so manual findings are scored and diffed consistently

Tested on muni.org (Revize) and alaska.gov (blocks script injection; fallback path).
