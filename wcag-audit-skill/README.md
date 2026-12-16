# WCAG Accessibility Audit Skill for Claude

A Claude skill that performs automated WCAG 2.1 AA accessibility audits of web pages, with a separate WCAG 2.2 readiness check, using three complementary data sources: axe-core automated scanning, Chrome accessibility tree analysis, and manual DOM inspection.

WCAG 2.1 AA is the technical standard in the DOJ's ADA Title II web rule for state and local governments. After DOJ's April 2026 extension, entities with a population of 50,000 or more must comply by **April 26, 2027**, and smaller entities and special districts by **April 26, 2028**. See [`references/legal-and-standards.md`](references/legal-and-standards.md) (checked December 2026; not legal advice).

A personal project by Brendan Babb.

## Features

- **5 modes**: Single-page deep dive, batch crawl (5-10 pages), before/after diff, tracking spreadsheet export, and a government readiness report
- **Built for public entities**: works out which ADA Title II deadline applies, samples the pages residents use to get services, inventories vendor-hosted services, sister sites and documents, and gives every fix an owner and a priority
- **Checks beyond axe-core**: reflow at 320 px, text spacing, focus hidden by sticky headers, self-moving carousels, vague links, controls keyboards can't reach
- **3 data sources**: axe-core 4.14.1 (pinned, jsDelivr with cdnjs fallback), Chrome accessibility tree, manual DOM checks
- **WCAG 2.2 readiness**: target size, focus not obscured, dragging, accessible authentication and more, reported separately from the 2.1 legal score
- **Title II aware**: flags content that may fall under the rule's exceptions instead of dropping it
- **Tool call efficient**: about 7-11 calls for a single page, 13 for a 5-page batch, about 28 for a 10-page government readiness audit
- **SharePoint-aware**: Filters noise from empty web part zones, Google Translate widget clutter, and identifies template-level vs page-specific issues
- **Actionable output**: Every issue includes a specific fix suggestion, WCAG criterion mapping, and severity classification

## Quick start

### Claude.ai
1. Download the skill files from this repo
2. Go to Claude.ai → Settings → Features → Skills
3. Upload the `.skill` file
4. Install [Claude in Chrome](https://chromewebstore.google.com/) for full 3-source audits

### Claude Code
Copy the `wcag-audit-skill/` folder from this repo into your skills folder as `wcag-audit/`.

## Example prompts

```
# Single-page deep dive
"Audit https://www.baltimorecity.gov/ for WCAG accessibility"

# Batch audit a section
"Run a batch WCAG audit on the top 5 pages of baltimorecity.gov"

# Before/after comparison
"Re-audit the Baltimore homepage and compare to the baseline"

# Export for leadership
"Export the audit results to a tracking spreadsheet"

# Government readiness
"We're a city of 90,000. Are we ready for the ADA web deadline? Audit our site and tell us what to fix first and which vendors to contact"
```

## Skill files

| File | Description |
|------|-------------|
| `SKILL.md` | Core skill definition with all 5 modes, tool call budgets, scoring formula |
| `references/axe-core-scripts.md` | Combined audit script, quick scan script, detail extraction snippets |
| `references/wcag-quick-ref.md` | Most commonly violated WCAG 2.1 criteria plus WCAG 2.2 additions, with fix patterns |
| `references/government-playbook.md` | For cities, counties and state agencies: entity profile and deadline, service-first page lists, inventories, owners, priorities, report and vendor-request outlines, state laws |
| `references/legal-and-standards.md` | ADA Title II and Section 504 deadlines and exceptions, WCAG 2.2 / 3.0 status, WCAG-EM 2.0, official links |

## Scoring

Each page starts at 100 and loses points per violation type:
- Critical: -15 (missing labels, no keyboard access)
- Serious: -8 (contrast failures, missing alt text)
- Moderate: -3 (missing landmarks, heading gaps)
- Minor: -1 (empty containers, inconsistent markup)

Only WCAG 2.0/2.1 A/AA failures are scored. WCAG 2.2-only findings appear in a separate readiness section.

| Score | Status |
|-------|--------|
| 90-100 | Good |
| 70-89 | Needs work |
| 50-69 | Poor |
| < 50 | Failing |

## Limitations

- Sites with a strict Content Security Policy (many state and federal sites) block axe-core injection; the skill then runs its structural checks only and says so
- Vendor-hosted pages and embedded frames are listed but not scanned unless opened directly

- Automated tools catch only part of WCAG issues; most WCAG 2.2 criteria need manual checks
- Color contrast measurements may not account for background images
- Keyboard navigation should be tested manually
- Screen reader testing with NVDA/JAWS/VoiceOver remains essential
- PDF and embedded content require separate audits

## Credits

- [axe-core](https://github.com/dequelabs/axe-core) by Deque Systems
- [WCAG 2.1](https://www.w3.org/WAI/WCAG21/quickref/) and [WCAG 2.2](https://www.w3.org/WAI/WCAG22/quickref/) by W3C
- [ADA Title II web rule](https://www.ada.gov/title-ii-web-rule/) (U.S. DOJ)
- [WCAG-EM 2.0](https://www.w3.org/WAI/test-evaluate/conformance/wcag-em/) for page sampling
- Inspired by [Santi Garces' Civic Analytics Skills](https://sgarcese.github.io/Civic-Analytics-Agent-Workflow-Claude-Skill/)
- Built with Claude by Anthropic

## License

MIT License
