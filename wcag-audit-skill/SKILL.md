---
name: wcag-audit
description: >
  Audit web pages for WCAG 2.1 AA accessibility compliance (the standard in the DOJ
  ADA Title II and HHS Section 504 rules), with a separate WCAG 2.2 readiness check,
  using axe-core, Chrome accessibility tree analysis, and manual DOM inspection. Supports single-page audit,
  batch crawl of multiple URLs with a rolled-up scorecard, before/after diff to measure
  remediation progress, tracking spreadsheet export for leadership reporting, and a
  government readiness report for cities, counties and state agencies (deadline that
  applies, service-first sampling, vendor and document inventories, an owner and
  priority for every fix).
  Use whenever someone asks about accessibility, ADA compliance, WCAG compliance,
  Section 508, the ADA Title II web rule or its deadlines, screen reader issues, or says things like "audit this page", "check
  these URLs for accessibility", "compare before and after", "track our accessibility
  scores", or references WCAG criteria by number. Also triggers for building accessibility
  QA tools or checking government websites. Requires Claude in Chrome for full audit;
  partial audit available via web_fetch if browser tools are unavailable.
---

# WCAG 2.1 AA Accessibility Audit Skill (with WCAG 2.2 readiness)

## Overview

This skill performs comprehensive accessibility audits of web pages using up to three
complementary data sources, then synthesizes findings into prioritized, actionable
reports with specific fix suggestions.

**Five operating modes:**

1. **Single-page audit** (default) — Deep audit of one URL with full issue report
2. **Batch crawl** — Audit multiple pages on a domain with a rolled-up scorecard,
   identifying template-level vs page-specific issues
3. **Before/after diff** — Compare two audit runs to measure remediation progress,
   with narrative summaries suitable for leadership reporting
4. **Tracking spreadsheet** — Export results to a structured XLSX file for
   longitudinal tracking, team handoff, and compliance reporting
5. **Government readiness report** — For a city, county, state agency or special
   district: which deadline applies, an audit of the pages residents use to get
   services, inventories of vendor-hosted services and documents, and a plan with an
   owner and priority for each fix

**The three audit data sources are:**

1. **axe-core automated scan** — Inject the axe-core library into the live page and
   run it against WCAG 2.0 A/AA, WCAG 2.1 A/AA, WCAG 2.2 A/AA and best-practice
   rules (axe-core 4.14.1, pinned). Only 2.0/2.1 A/AA failures count toward the score.

2. **Accessibility tree analysis** — Use `read_page` with `filter: "all"` to get the
   Chrome accessibility tree. Reveals missing landmarks, heading hierarchy gaps,
   unlabeled navigations, and structural issues.

3. **Manual DOM inspection** — Use `javascript_tool` to check for skip links, `lang`
   attribute, images without `alt`, form inputs without labels, vague link text,
   click handlers that keyboards can't reach, zoom blocking, missing `autocomplete`,
   and the WCAG 2.1 criteria axe-core can't test (reflow at 320 px, text spacing).
   The same call collects the government inventory (documents, embeds, vendor hosts).

## Standard and Legal Context (read before writing any report)

- **Audit standard: WCAG 2.1 Level AA.** It is the technical standard in both the
  DOJ ADA Title II rule (state and local governments) and the HHS Section 504 rule.
  Score, pass/fail and "compliance" language are based on 2.1 AA only.
- **Current deadlines (checked Dec 2026):** Title II entities with population
  50,000+ must comply by **April 26, 2027**; smaller entities and special districts
  by **April 26, 2028** (DOJ Interim Final Rule, April 20, 2026). HHS Section 504
  recipients with 15+ employees by **May 11, 2027**. The extensions do not pause the
  general ADA duty, which applies now.
- **WCAG 2.2** (ISO/IEC 40500:2025) is reported as a separate **readiness** section,
  never mixed into the 2.1 score. **WCAG 3.0** is still a Working Draft; don't audit
  against it.
- When an issue sits in content that may fall under a Title II exception (archived
  content, pre-deadline PDFs, third-party posts, individualized password-protected
  documents, old social posts), flag "possible exception: verify" rather than dropping it.
- Dates and drafts change. Details, exceptions, and links are in
  `references/legal-and-standards.md`; say in each report when they were last checked,
  and that the report is not legal advice.

## CRITICAL: Tool Call Budget Awareness

**Every tool call costs against a per-conversation limit.** The skill MUST minimize
tool calls, especially in batch mode. Failure to do so causes conversations to hit
limits mid-audit, requiring the user to say "continue" repeatedly.

**Tool call budget per mode:**
- Single-page audit: ~7-11 tool calls (acceptable), including the 2.1 extra checks and 2.2 checks
- Batch audit: ~2 tool calls per page + ~3 for setup/report (target)
- Before/after diff: ~12-16 tool calls total (two single-page audits + comparison)

**Key efficiency rules:**
1. ALWAYS combine axe-core load + scan + manual checks into ONE javascript_tool call
2. In batch mode, SKIP the read_page accessibility tree (it's huge and redundant with
   axe-core for violation counting)
3. NEVER use separate tool calls for "wait then check if done" — use the combined
   script with built-in waiting
4. Check if axe-core is already loaded before re-injecting it
5. Prefix async scripts with `await` (`await (async () => { ... })()`). Without it
   `javascript_tool` returns `{}`; the combined result is then on `window.__wcagAudit`

## Prerequisites

**Required:**
- Claude in Chrome browser tools (read_page, javascript_tool, navigate, tabs_context_mcp)
- The target page must be open in a Chrome tab in the MCP tab group

**Fallback mode (partial audit):**
- If browser tools are unavailable, use `web_fetch` to get page content
- Note in the report that the audit is partial and which checks could not be performed

## Handling Content Security Policy (CSP) Blocking

Some government and security-conscious sites (e.g. nist.gov, many federal .gov domains)
enforce Content Security Policies that block injection of third-party scripts like
axe-core from cdn.jsdelivr.net and cdnjs.cloudflare.com. When this happens:

1. **The combined audit script will catch the error** — it tries jsDelivr, then
   cdnjs, and if both fail returns `error: "CDN blocked: ..."` with the manual checks
   still filled in, instead of crashing.

2. **Automatically fall back to quick scan mode.** Run the manual DOM checks script
   (no external CDN dependency) instead. This still catches: missing skip links,
   missing main landmark, unlabeled navs, images without alt, form inputs without
   labels, heading hierarchy, external links without new-tab warnings, lang attribute,
   positive tabindex, iframes without titles.

3. **Note in the report** that axe-core could not load due to the site's CSP, and
   list what could NOT be checked: color contrast ratios, ARIA attribute validation,
   list structure, link-in-text-block contrast, and other axe-core-only rules.

4. **Do NOT retry the CDN load** on subsequent pages of the same site — if the CSP
   blocks it on the first page, it will block it on all pages. Switch to quick scan
   for the entire batch.

**How to detect CSP blocking:** the combined result has `error` starting with
"CDN blocked" and an empty `violations` list.
You can also check the browser console for CSP violation messages using
`read_console_messages` with pattern `"content-security-policy|CSP|blocked"`.

**Sites known to block axe-core CDN injection:**
- nist.gov (federal CSP)
- census.gov (federal CSP)
- alaska.gov (state portal; confirmed Dec 2026) — expect this on many state sites
- Many other .gov and .mil domains
- Sites using strict `script-src` directives that allow neither CDN

**Alternative for full axe-core audits on CSP-restricted sites:** Suggest the user
install the axe DevTools browser extension (by Deque), which runs axe-core natively
within DevTools and is not subject to CSP restrictions. The skill's manual checks
still complement the extension's findings.

## Mode 1: Single-Page Audit Workflow

### Step 1: Establish browser context

Get the tab context and verify the target page is loaded.

```
Use tabs_context_mcp to find available tabs.
If the target URL is not already open, navigate to it.
Record the tabId for all subsequent tool calls.
```

### Step 2: Pull the accessibility tree

**Only in single-page mode.** Skip this step entirely in batch mode.

```
Use read_page with:
  - depth: 8 (deeper if the page is complex)
  - filter: "all"
  - tabId: <target tab>
```

From the tree, extract and note:
- **Heading hierarchy**: List all headings (H1-H6) and their text. Flag if H1 is
  missing or levels are skipped.
- **Landmarks**: Count `navigation`, `main`, `complementary`, `banner`, `contentinfo`
  landmarks. Flag if main is missing. Check if nav elements have aria-labels.
- **Unlabeled interactive elements**: Links, buttons, inputs that show as `link [ref_N]`
  with no accessible name.
- **Empty containers**: Named containers that are empty but visible in the tree.

### Step 3: Run combined axe-core + manual checks (ONE tool call)

**This is the most important efficiency optimization.** Use the combined audit script
from `references/axe-core-scripts.md` (Script: Combined Audit) that performs ALL of
the following in a single javascript_tool call:

1. Loads axe-core from CDN (with built-in wait)
2. Runs the axe-core scan
3. Runs all manual DOM checks
4. Returns everything as one JSON blob

See `references/axe-core-scripts.md` for the exact script. The key is that it uses
a Promise-based approach to load axe-core, wait for it, run the scan, run manual
checks, and return combined results — all in one execution.

### Step 4: Synthesize and present findings

Merge findings from all sources, deduplicating where they overlap. For each finding:

1. **Classify severity** using axe-core's impact levels:
   - **Critical**: Blocks access entirely (missing form labels, no keyboard access)
   - **Serious**: Major barrier (contrast failures, missing alt text, broken ARIA)
   - **Moderate**: Significant but not blocking (missing landmarks, heading gaps)
   - **Minor**: Polish issues (inconsistent markup, empty containers)

2. **Tag the source**: axe-core, a11y tree, manual, or multiple sources.

   **Tag the bucket** from the combined result: `legal` (WCAG 2.0/2.1 A/AA, scored),
   `wcag22` (2.2-only, readiness section), `best-practice` (guidance). Treat axe's
   `incomplete` results as "needs manual review", never as passes.

3. **Map to WCAG criterion**: Include the specific WCAG 2.1 success criterion number
   and level (A, AA, AAA). Common mappings:
   - 1.1.1 Non-text Content (A) — images, icons, media
   - 1.3.1 Info and Relationships (A) — headings, lists, landmarks, ARIA
   - 1.4.3 Contrast Minimum (AA) — text color contrast
   - 2.1.1 Keyboard (A) — keyboard accessibility
   - 2.4.1 Bypass Blocks (A) — skip links
   - 2.4.4 Link Purpose (A) — descriptive link text
   - 3.1.1 Language of Page (A) — lang attribute
   - 4.1.2 Name, Role, Value (A) — form labels, button names, ARIA
   - 2.5.8 Target Size Minimum (AA, **WCAG 2.2**) — controls under 24×24 px
   - 2.4.11 Focus Not Obscured (AA, **WCAG 2.2**) — sticky headers covering focus

   Never cite 4.1.1 Parsing as a failure: it was removed in WCAG 2.2 and is treated
   as always satisfied for HTML.

4. **Write a specific fix suggestion** for each issue. Fixes should be concrete,
   scoped, and prioritized.

### Manual check mapping

How each `manual` value from the combined script becomes a finding. Use the key as
the issue ID in diffs and tracking sheets. Where axe-core reports the same thing,
keep one finding and tag both sources. "Review" items are not scored until confirmed.

| Key and condition | WCAG | Severity | Bucket |
|---|---|---|---|
| `htmlLang` empty | 3.1.1 (A) | Serious | legal |
| `imgsNoAlt` > 0 | 1.1.1 (A) | Critical | legal |
| `formsNoLabel` > 0 | 4.1.2, 1.3.1 (A) | Critical | legal |
| `iframesNoTitle` > 0 | 4.1.2 (A) | Serious | legal |
| `zoomBlocked` | 1.4.4 (AA) | Serious | legal |
| reflow script `overflowPx` > 0 | 1.4.10 (AA, 2.1) | Serious | legal |
| text spacing script lists clipped text | 1.4.12 (AA, 2.1) | Moderate | legal |
| `clickableNotFocusable` > 0 | 2.1.1 (A) | Serious | legal, review: confirm by keyboard |
| `autocompleteMissing` > 0 | 1.3.5 (AA, 2.1) | Moderate | legal, review: only fields about the user |
| `vagueLinks` > 0 | 2.4.4 (A) | Moderate | legal, review: context may explain the link |
| `positiveTabindex` > 0 | 2.4.3 (A) | Moderate | legal, review |
| `autoplayMedia` > 0 | 1.4.2 (A) | Serious | legal, review: over 3 seconds with no stop control |
| `skipLink` false **and** `mainLandmark` false | 2.4.1 (A) | Serious | legal |
| `skipLink` false, main landmark present | 2.4.1 | Moderate | best-practice |
| `h1` false or `headingSkips` > 0 | 1.3.1 | Moderate | best-practice |
| `mainLandmark` false | 1.3.1 | Moderate | best-practice |
| `navCount` > 1 and `navsLabeled` < `navCount` | 1.3.1 | Minor | best-practice |
| `extLinksNoWarn` > 0 | 3.2.5 (AAA) | Advisory | not scored |
| `media` > 0 | 1.2.2, 1.2.5 | Review | captions and audio description need a person |
| `imgsEmptyAlt` > 0 | 1.1.1 | Review | confirm the images are decorative |
| `gov.docLinks`, `gov.embedHosts`, `gov.serviceHosts` | none | Info | list as not covered by this audit |

### Step 4a: WCAG 2.1 checks axe-core can't do (single-page mode)

Run the "Text spacing and reflow" script (one call) for 1.4.12 and 1.4.10. If the
combined result's `incomplete` includes `color-contrast`, run the "Contrast review
helper" (one call) and zoom on any group it can't settle. Both are in
`references/axe-core-scripts.md`. In batch mode, run them on the home page and one
page per template only.

### Step 4b: WCAG 2.2 readiness checks (single-page mode only)

axe-core automates little of WCAG 2.2 (mainly `target-size`). After the combined
audit, use the `manual` signals it returned and, where present, check by hand:

- **2.4.11 Focus Not Obscured** — if `stickyOrFixed` > 0 or the page has carousels,
  run the "Focus not obscured and motion" script (one call). It also checks 2.2.2
  (carousels that move on their own without a pause control), which is a scored
  WCAG 2.0 A criterion. Then press Tab a few times and zoom on the focused element
  to confirm the focus indicator is visible (2.4.7).
- **2.5.8 Target Size** — run the Target size detail script for named elements.
- **2.5.7 Dragging Movements** — if `draggable` > 0 (or maps, sliders, sortable
  lists), confirm a single-pointer alternative exists.
- **3.3.8 Accessible Authentication** — if `passwordPasteBlocked` > 0, flag it
  (blocking paste defeats password managers). Note CAPTCHAs that need puzzle-solving.
- **3.2.6 Consistent Help** and **3.3.7 Redundant Entry** — batch mode only, by
  comparing where help/contact links sit across pages; otherwise list as manual.

Report these as "WCAG 2.2 readiness: likely issue / needs review / not applicable".

### Step 5: Present the report

Present findings using the Visualizer tool as an interactive dashboard with:

- **Summary metrics**: Count of critical, serious, moderate, minor issues + passing,
  plus "needs review" (axe incomplete) and a separate WCAG 2.2 readiness count
- **Standard banner**: "Audited against WCAG 2.1 AA (ADA Title II standard). Large
  public entities must comply by April 26, 2027." Adjust to the entity type.
- **Category filters**: Buttons to filter by category
- **Issue cards**: Title, severity badge, source badge(s), WCAG criterion, description,
  affected elements, and fix suggestion
- **Methodology footer**: audit sources, axe-core version from `axeVersion`, date,
  and "not legal advice"

Use severity colors:
- Critical: `var(--color-background-danger)` / `var(--color-text-danger)`
- Serious: `#FAEEDA` / `#854F0B` (amber)
- Moderate: `var(--color-background-info)` / `var(--color-text-info)`
- Minor: `var(--color-background-secondary)` / `var(--color-text-secondary)`

Use source badges:
- axe-core: green badge (`#E1F5EE` / `#0F6E56`)
- a11y tree: blue badge (`#E6F1FB` / `#185FA5`)
- manual: purple badge (`#EEEDFE` / `#534AB7`)

## Important Caveats to Include in Every Report

Always note these limitations:

1. **Automated tools catch only part of WCAG issues** (commonly cited as 30-40% of
   criteria; Deque's data puts it higher by issue volume). The rest need human
   judgment, and most new WCAG 2.2 criteria can't be fully automated.
2. **Color contrast measurements** depend on computed styles and may not account for
   background images, gradients, or dynamic state changes.
3. **Keyboard navigation** should be manually tested by tabbing through the page.
4. **Screen reader testing** with actual assistive technology is essential.
5. **PDF and embedded content** accessibility requires separate audits. Under Title II,
   PDFs posted before the compliance date may be exempt unless people still use them
   to apply for or take part in a service (forms, applications, current notices).

## Handling Common Platforms

### SharePoint (Classic/2013/2016/2019)

- Empty web part zones clutter the a11y tree
- `aria-labelledby` on divs with no ARIA role
- Master page controls global nav, search, breadcrumbs, footer — flag template-level
  fixes separately
- Google Translate widget injects hundreds of generic focusable elements into the
  accessibility tree — note this as noise, not a real issue

### WordPress

- Check theme-generated markup for heading hierarchy
- Plugin-generated forms often lack proper labels

### Revize, Granicus and other government CMSs

- Global header, mega-menu, alert banners and footer come from the template — group
  their findings as template-level, fixed once by the vendor or site admin.
- Third-party embeds (agenda/meeting portals, payment, GIS viewers, permitting
  portals) are often iframes from another vendor. Audit the iframe source URL
  separately and note that under Title II the entity is still responsible for
  content provided through contracts.
- Cookie and translation widgets often add unlabeled controls; report them once.
- Accessibility overlay widgets (UserWay, accessiBe, AudioEye and similar) show up
  in `gov.widgetHosts`. Note their presence neutrally; findings are for the page's
  own code and an overlay does not change them.
- Revize sites (seen on muni.org, Dec 2026): the skip link targets `#rz-content-wrap`;
  the home page may have no `<h1>` (first heading is a hidden "Main Menu" `<h5>`);
  footer links sit outside landmarks; a UserWay widget and a Revize chatbot iframe
  are loaded; tiny-slider (`tns`) carousels put `aria-label`
  on a plain `div` (add `role="group"`) and use 12×12 px pagination dots; hero quick
  links over photos leave contrast for manual review.

### React/SPA

- Dynamic content may not be present when axe-core runs
- Route changes may not announce to screen readers

---

## Mode 2: Batch Crawl Audit

### CRITICAL: Efficiency-First Design

Batch mode is designed to audit multiple pages within a tight tool call budget.
It deliberately trades depth for breadth compared to single-page mode:

- **NO accessibility tree analysis** (read_page) — too large per page, redundant
  with axe-core for violation counting
- **ONE combined audit tool call per page** after navigation
- **NO separate `wait` calls** — the combined script handles timing internally
- **Total target: 2 tool calls per page** (navigate + combined audit script)

### Page limits

- **Default: 5 pages**
- User can override: "audit up to 10 pages"
- **Hard cap: 10 pages** regardless of user request
- If user asks for more than 10, explain: "I'll audit 10 pages to stay within tool
  call limits. For broader coverage, we can run additional batches in follow-up
  conversations, or I can do a quick structural scan (no axe-core) of more pages."

If the discovered URL list exceeds the limit, present the full list and ask the user
to confirm or select pages. Always show the total discovered count.

### Quick scan mode (optional, for 10+ pages)

If the user asks for a quick scan, structural scan, or wants to cover many pages fast,
skip axe-core entirely and only run the manual DOM checks script. This takes ONE tool
call per page (no CDN load needed) and can cover 15-20 pages within budget.

Quick scan catches: missing skip links, missing main landmark, unlabeled navs, images
without alt, form inputs without labels, heading hierarchy issues, external links
without warnings, positive tabindex, lang attribute.

Quick scan does NOT catch: color contrast ratios, ARIA attribute misuse, list structure
violations, or other axe-core-only rules. Note these gaps in the report.

### Choosing pages (WCAG-EM 2.0)

When the user asks for a site-wide picture rather than specific URLs, pick the sample
the way W3C's WCAG-EM 2.0 recommends: the home page, one page per distinct template
(department landing, news item, event, form page, search results), the most-used
service pages (pay, apply, report a problem), and at least one page with a form and
one with a table or map. Say which templates the sample covers.

### Batch workflow

1. **Collect the URL list** (1 tool call). Use `javascript_tool` to extract internal
   links from the starting page:

   ```javascript
   Array.from(document.querySelectorAll('a[href]'))
     .map(a => a.href)
     .filter(h => h.startsWith('https://TARGET_DOMAIN/TARGET_PATH'))
     .filter(h => !h.includes('#') && !h.endsWith('.pdf') && !h.endsWith('.doc'))
     .filter((v, i, a) => a.indexOf(v) === i)
     .slice(0, 20)
   ```

   Apply the page limit and present to the user for confirmation.

2. **Audit each page** (2 tool calls per page). For each URL:
   - `navigate` to the page (1 tool call)
   - Run the **Combined Batch Audit** script from `references/axe-core-scripts.md`
     (1 tool call) — this loads axe, runs scan, runs manual checks, returns JSON.
     If it returns `error`, switch the rest of the batch to the Quick Scan Script.
   - Store results in conversation context (no tool call needed)
   - Report brief progress inline: "Audited 3/5 pages..."

   **DO NOT** use `computer:wait` between navigate and the audit script.
   **DO NOT** use `read_page` in batch mode.
   **DO NOT** use separate tool calls for "load axe", "run axe", "extract results",
   "run manual checks" — the combined script does ALL of this in ONE call.

3. **Identify site-wide patterns.** After all pages, analyze which violations appear
   on 80%+ of pages — these are template-level issues.

4. **Present a rolled-up scorecard** using the Visualizer (1 tool call).

5. **Offer to export** to a tracking spreadsheet (Mode 4).

**Example tool call budget for a 5-page batch:**
- tabs_context_mcp: 1
- javascript_tool (discover URLs): 1
- navigate + combined audit × 5 pages: 10
- Visualizer report: 1
- **Total: 13 tool calls** ✓

A 10-page batch is the same pattern: 23 tool calls.

### Scoring formula

- Start at 100
- Subtract 15 per critical violation type (per unique violation ID, not per element)
- Subtract 8 per serious violation type
- Subtract 3 per moderate violation type
- Subtract 1 per minor violation type
- Floor at 0
- Manual findings count as one violation type each, at the severity in the Manual
  check mapping table. "Review" and "Advisory" rows do not change the score.
- Count only `bucket: "legal"` violations (WCAG 2.0/2.1 A/AA). Best-practice-only
  violations subtract 1 each regardless of impact. WCAG 2.2-only violations do not
  change the score; show them as a separate readiness count.

Score interpretation:
- 90-100: Good (minor issues only)
- 70-89: Needs work (some serious issues)
- 50-69: Poor (multiple serious/critical issues)
- Below 50: Failing (significant barriers to access)

### Batch report Visualizer template

Present as an interactive HTML with chart and data table:

```
[Site scorecard header]
[Summary metrics: pages audited, average score, template issues, worst page]
[Horizontal bar chart: scores by page, color-coded by status]
[Data table: page, section, score, status, critical/serious/moderate/minor counts]
[Template-level issues: cards with severity, WCAG criterion, fix suggestions]
[Page-specific issues: worst offenders highlighted]
[Methodology footer with export button via sendPrompt]
```

---

## Mode 3: Before/After Diff

Compare two audit runs of the same page to measure remediation progress.

### Workflow

1. **Establish baseline.** Either use results from earlier in the conversation,
   or run a fresh single-page audit as baseline.
2. **Run the current audit.** Full single-page audit on the current page state.
3. **Compute the diff.** Compare violation IDs between baseline and current:
   - **Resolved**: in baseline, NOT in current → green
   - **New**: in current, NOT in baseline → red
   - **Persisting**: in both → amber
   - **Improved**: same ID but fewer affected nodes → blue
   - If `axeVersion` differs between runs, say so: rule changes can resolve or add
     issues without any site change.
4. **Present the diff report** using Visualizer with score change, progress metrics.
5. **Generate a narrative summary** suitable for pasting into email or report.

---

## Mode 4: Tracking Spreadsheet

Generate an XLSX file that logs accessibility scores per page over time.

### Workflow

1. Collect audit data from the current conversation.
2. If a Sheets artifact type is available and the user did not ask for an .xlsx
   file, build it as a Sheet (it exports to .xlsx). Otherwise load the xlsx skill.
3. Generate the file with these sheets:

   **Sheet 1: Score Summary** — URL, title, date, score, severity counts, status
   **Sheet 2: All Issues** — URL, issue ID, severity, WCAG criterion, description,
   fix suggestion, source, scope (template/page), status (open)
   **Sheet 3: Template-Level Issues** (if batch) — issues on 80%+ of pages
   **Sheet 4: Audit Metadata** — date, axe-core version, standard (WCAG 2.1 AA),
   applicable legal deadline, methodology
   **For government audits** add to Sheet 2: Owner, Priority (P1-P4), Service
   affected, Vendor, Possible exception, Target date; and add sheets for the
   third-party service inventory and the document inventory
   **WCAG 2.2 readiness** columns or sheet — kept apart from the scored issues

4. Deliver the file (send it to the user, or publish the Sheet).

---

## Mode 5: Government Readiness Report

For a city, county, state agency, special district or other public entity that
wants to know where it stands against the ADA Title II web rule and what to do
next. Read `references/government-playbook.md` before starting; it has the detail
for every step.

### How to trigger

"Are we ready for the ADA deadline", "accessibility readiness report for the city",
"what do we need to fix before April 2027", "audit our state agency site", "which
of our vendors do we need to talk to", or any audit request that names a government
and asks for a plan rather than a page score.

### Workflow

1. **Entity profile.** Establish entity type, population and whether HHS funding
   applies (playbook section 1). If the conversation doesn't say, ask one short
   question; if nobody is there to answer, state the assumption in the report's
   first line. This sets the deadline shown in the report.
2. **Service-first sample.** Pick up to 10 pages from the playbook's city/county or
   state-agency list (section 3), using the site's own navigation and "popular
   services" links to find them. Show the list before auditing.
3. **Batch audit** those pages (Mode 2 workflow and budget). Run the text spacing
   and reflow script on the home page and one service page.
4. **Follow one service to its vendor.** For the most important service that hands
   off to another host (usually payments or permits), navigate to the vendor page
   and run the combined audit there too. Report it under the vendor's host. Do not
   sign in, submit forms or enter data.
5. **Build the inventories** by merging `manual.gov` across pages: third-party
   services, sister sites, documents, media, widgets, accessibility statement
   (playbook section 4). Open the accessibility statement and check it (section 8).
6. **Assign an owner and a priority** to every finding (sections 5 and 6).
7. **Deliver the readiness report** as a document, structured as in playbook
   section 7, and offer the tracking sheet (Mode 4, with Owner, Priority, Service
   affected, Vendor, Possible exception and Target date columns, plus inventory
   sheets), a half-page leadership summary, and draft vendor requests. Draft vendor
   requests for the user to send; never send them.

Follow the wording rules in playbook section 10: say what was tested and found,
never that a site "is compliant".

**Tool call budget for a 10-page readiness audit:** setup 2, pages 20, extra checks
2, one vendor page 2, statement page 1, report 1. About 28 calls. For more pages,
use quick scan for the extras or split into runs by department.

---

## Fallback Mode (No Browser Tools)

If Claude in Chrome is not available, perform a partial audit:

1. Use `web_fetch` to get page content
2. Analyze the markdown/text for: heading structure, link text quality, image
   references without alt text indicators, form structure
3. Note prominently that this is a **partial audit** and which checks could not
   be performed (contrast measurement, a11y tree, axe-core scan, keyboard checks)
4. Recommend the user connect Claude in Chrome for a full audit

---

## References

- `references/wcag-quick-ref.md` — most commonly violated WCAG 2.1 AA criteria and
  the WCAG 2.2 additions, with fix patterns. Consult when writing fixes.
- `references/axe-core-scripts.md` — the combined audit, quick scan and detail scripts.
- `references/legal-and-standards.md` — Title II / Section 504 deadlines and
  exceptions, WCAG version status, WCAG-EM 2.0, and links to official resources.
- `references/government-playbook.md` — for public entities: entity profile and
  deadline, service-first page lists, inventories, owners, priorities, report and
  vendor-request outlines, accessibility statement check, state laws.
