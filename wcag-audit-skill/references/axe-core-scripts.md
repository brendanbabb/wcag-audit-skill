# axe-core Injection Scripts

These scripts are designed to be run via `javascript_tool` in Claude in Chrome.
The primary design goal is **minimizing tool calls** — each script is self-contained
and does not require follow-up "check if done" calls.

## Combined Batch Audit Script (PRIMARY — use this for batch mode)

This is the **most important script**. It performs the ENTIRE audit in ONE tool call:
loads axe-core, waits for it, runs the scan, runs manual DOM checks, and returns
combined results as JSON. Use this for every page in batch mode.

```javascript
(async () => {
  const AXE_VERSION = '4.14.1';
  const CDNS = [
    'https://cdn.jsdelivr.net/npm/axe-core@' + AXE_VERSION + '/axe.min.js',
    'https://cdnjs.cloudflare.com/ajax/libs/axe-core/' + AXE_VERSION + '/axe.min.js'
  ];
  const load = src => new Promise((resolve, reject) => {
    const s = document.createElement('script');
    s.src = src;
    s.onload = resolve;
    s.onerror = () => reject(new Error('CDN blocked: ' + src));
    document.head.appendChild(s);
  });

  // Step 1: Load axe-core if not already loaded (try each CDN once)
  let axeError = null;
  if (typeof axe === 'undefined') {
    for (const src of CDNS) {
      try { await load(src); axeError = null; break; }
      catch (e) { axeError = e.message; }
    }
  }

  // Step 2: Run axe-core scan (2.0 + 2.1 A/AA, 2.2 A/AA, best practice)
  let axeResults = null;
  if (typeof axe !== 'undefined') {
    try {
      axeResults = await axe.run(document, {
        runOnly: { type: 'tag', values: [
          'wcag2a', 'wcag2aa', 'wcag21a', 'wcag21aa',
          'wcag22a', 'wcag22aa', 'best-practice'
        ] }
      });
      window.__axeResults = axeResults;  // kept for the detail scripts below
    } catch (e) { axeError = 'axe.run failed: ' + e.message; }
  }

  // Which bucket a violation belongs in:
  //   'legal'     -> WCAG 2.0/2.1 A/AA: counts toward the score (DOJ/HHS standard)
  //   'wcag22'    -> only tagged WCAG 2.2: reported as readiness, not scored
  //   'best-practice' -> neither: reported, scored only as minor guidance
  const LEGAL = ['wcag2a', 'wcag2aa', 'wcag21a', 'wcag21aa'];
  const bucket = tags =>
    tags.some(t => LEGAL.includes(t)) ? 'legal'
    : tags.some(t => t === 'wcag22a' || t === 'wcag22aa') ? 'wcag22'
    : 'best-practice';

  // Step 3: Run manual DOM checks (no CDN needed, always runs)
  const manual = {
    htmlLang: document.documentElement.getAttribute('lang'),
    h1: !!document.querySelector('h1'),
    headings: Array.from(document.querySelectorAll('h1,h2,h3,h4,h5,h6'))
      .map(h => h.tagName).join(','),
    // Skip link: any of the first 5 links that points to an in-page id and says "skip"
    skipLink: Array.from(document.querySelectorAll('a[href^="#"]')).slice(0, 5)
      .some(a => /skip/i.test(a.textContent + (a.getAttribute('aria-label') || ''))
        && a.getAttribute('href').length > 1
        && !!document.getElementById(decodeURIComponent(a.getAttribute('href').slice(1)))),
    mainLandmark: !!document.querySelector('main, [role="main"]'),
    navCount: document.querySelectorAll('nav, [role="navigation"]').length,
    navsLabeled: Array.from(document.querySelectorAll('nav, [role="navigation"]'))
      .filter(n => n.getAttribute('aria-label') || n.getAttribute('aria-labelledby'))
      .length,
    imgsNoAlt: Array.from(document.querySelectorAll('img'))
      .filter(i => !i.hasAttribute('alt')).length,
    imgsEmptyAlt: document.querySelectorAll('img[alt=""]').length,
    formsNoLabel: Array.from(
      document.querySelectorAll('input:not([type="hidden"]), select, textarea')
    ).filter(el => {
      const id = el.id;
      return !(id && document.querySelector('label[for="' + id + '"]'))
        && !el.getAttribute('aria-label')
        && !el.getAttribute('aria-labelledby')
        && !el.closest('label');
    }).length,
    extLinksNoWarn: Array.from(document.querySelectorAll('a[target="_blank"]'))
      .filter(a => {
        const l = a.getAttribute('aria-label') || a.textContent || '';
        return !l.includes('new tab') && !l.includes('new window');
      }).length,
    positiveTabindex: Array.from(document.querySelectorAll('[tabindex]'))
      .filter(el => parseInt(el.getAttribute('tabindex')) > 0).length,
    // WCAG 2.2 signals (candidates for review, not verdicts)
    stickyOrFixed: Array.from(document.querySelectorAll('header, nav, div, aside, footer'))
      .filter(el => ['fixed', 'sticky'].includes(getComputedStyle(el).position)).length,
    passwordPasteBlocked: Array.from(document.querySelectorAll('input[type="password"]'))
      .filter(i => i.getAttribute('onpaste')).length,
    draggable: document.querySelectorAll('[draggable="true"]').length
  };

  // Step 4: Return combined results as compact JSON
  // (keep only wcag*/best-practice tags; axe 4.11+ also adds RGAA tags)
  return JSON.stringify({
    url: location.href,
    title: document.title,
    axeVersion: typeof axe !== 'undefined' ? axe.version : null,
    error: axeResults ? null : (axeError || 'axe-core unavailable'),
    violations: axeResults ? axeResults.violations.map(v => ({
      id: v.id,
      impact: v.impact,
      nodes: v.nodes.length,
      help: v.help,
      bucket: bucket(v.tags),
      tags: v.tags.filter(t => t.startsWith('wcag') || t === 'best-practice')
    })) : [],
    incomplete: axeResults ? axeResults.incomplete.length : null,
    passes: axeResults ? axeResults.passes.length : null,
    manual: manual
  });
})()
```

**If `error` is set:** axe-core did not run (usually a Content Security Policy). The
manual checks in the same result are still valid. Do not retry on other pages of the
same site; switch to the Quick Scan Script (see Known Issues below).

**Buckets:** only `bucket: "legal"` violations count toward the page score. Report
`wcag22` violations in a separate "WCAG 2.2 readiness" section. `incomplete` is the
number of checks axe could not decide (often contrast over images); list them as
"needs manual review", not as passes.

**Why this works in one call:** The script uses an async IIFE with `await` for both
axe-core loading and the axe scan. The `javascript_tool` in Claude in Chrome handles
Promise resolution — when the IIFE returns a Promise, the tool waits for it to resolve
before returning the result. No separate "wait" or "check if done" call is needed.

**Version pinning:** The script pins axe-core 4.14.1 (latest on npm as of December
2026) so that before/after diffs compare like with like. Record `axeVersion` from the
result in every report. When bumping the version, note it in the tracking sheet,
because rule changes between versions can move issue counts on their own.
jsDelivr mirrors every npm release immediately; cdnjs can lag, so it is the fallback.

**axe-core caching:** The script checks `typeof axe === 'undefined'` before loading.
On the first page, it loads from CDN. On subsequent pages in the same tab, if the
page navigates to a new URL (which clears the page context), axe-core needs to reload.
However, the CDN response is typically cached by the browser, so subsequent loads are
near-instant.

---

## Quick Scan Script (manual checks only, NO axe-core)

Use this when covering many pages quickly (15-20) or when the CDN is blocked.
Returns structural accessibility data without color contrast or ARIA analysis.

```javascript
JSON.stringify({
  url: location.href,
  title: document.title,
  manual: {
    htmlLang: document.documentElement.getAttribute('lang'),
    h1: !!document.querySelector('h1'),
    headings: Array.from(document.querySelectorAll('h1,h2,h3,h4,h5,h6'))
      .map(h => h.tagName + ': ' + h.textContent.trim().substring(0, 40)).join(' | '),
    // Skip link: any of the first 5 links that points to an in-page id and says "skip"
    skipLink: Array.from(document.querySelectorAll('a[href^="#"]')).slice(0, 5)
      .some(a => /skip/i.test(a.textContent + (a.getAttribute('aria-label') || ''))
        && a.getAttribute('href').length > 1
        && !!document.getElementById(decodeURIComponent(a.getAttribute('href').slice(1)))),
    mainLandmark: !!document.querySelector('main, [role="main"]'),
    navCount: document.querySelectorAll('nav, [role="navigation"]').length,
    navsLabeled: Array.from(document.querySelectorAll('nav, [role="navigation"]'))
      .filter(n => n.getAttribute('aria-label') || n.getAttribute('aria-labelledby'))
      .length,
    imgsTotal: document.querySelectorAll('img').length,
    imgsNoAlt: Array.from(document.querySelectorAll('img'))
      .filter(i => !i.hasAttribute('alt')).length,
    imgsEmptyAlt: document.querySelectorAll('img[alt=""]').length,
    formsNoLabel: Array.from(
      document.querySelectorAll('input:not([type="hidden"]), select, textarea')
    ).filter(el => {
      const id = el.id;
      return !(id && document.querySelector('label[for="' + id + '"]'))
        && !el.getAttribute('aria-label')
        && !el.getAttribute('aria-labelledby')
        && !el.closest('label');
    }).length,
    extLinksNoWarn: Array.from(document.querySelectorAll('a[target="_blank"]'))
      .filter(a => {
        const l = a.getAttribute('aria-label') || a.textContent || '';
        return !l.includes('new tab') && !l.includes('new window');
      }).length,
    positiveTabindex: Array.from(document.querySelectorAll('[tabindex]'))
      .filter(el => parseInt(el.getAttribute('tabindex')) > 0).length,
    autoplayMedia: document.querySelectorAll('video[autoplay], audio[autoplay]').length,
    iframes: document.querySelectorAll('iframe').length,
    iframesNoTitle: Array.from(document.querySelectorAll('iframe'))
      .filter(f => !f.getAttribute('title')).length
  }
})
```

---

## Single-Page Detail Scripts

These scripts are for **single-page mode only** where you want deeper detail on
specific violation types. Each is a separate tool call. They read
`window.__axeResults`, which the combined script stores. If the page was reloaded
since, store it again with:

```javascript
(async () => {
  window.__axeResults = await axe.run(document, { runOnly: { type: 'tag', values: [
    'wcag2a','wcag2aa','wcag21a','wcag21aa','wcag22a','wcag22aa','best-practice'] } });
  return 'stored ' + window.__axeResults.violations.length + ' violations';
})()
```

### Violation detail extraction

```javascript
const r = window.__axeResults;
r.violations.map(v => {
  const nodeInfo = v.nodes.slice(0, 5).map(n =>
    n.target[0] + ' :: ' + n.failureSummary.substring(0, 150)
  );
  return '=== ' + v.id + ' (' + v.impact + ') ===\n' + nodeInfo.join('\n');
}).join('\n\n')
```

### Color contrast detail extraction

Only needed if color-contrast violations exist and you want measured ratios.

```javascript
const r = window.__axeResults;
const cc = r.violations.find(v => v.id === 'color-contrast');
if (cc) {
  cc.nodes.map(n => {
    const d = n.any[0] && n.any[0].data ? n.any[0].data : {};
    return n.target[0].substring(0, 80) + ' | fg:' + d.fgColor +
      ' bg:' + d.bgColor + ' ratio:' + d.contrastRatio +
      ' size:' + d.fontSize + '/' + d.fontWeight;
  }).join('\n')
} else {
  'No color contrast violations found'
}
```

### Target size detail (WCAG 2.2, 2.5.8)

Lists interactive elements smaller than 24×24 CSS px. axe's `target-size` rule also
checks spacing; use this list to confirm and to name the elements in fix suggestions.

```javascript
Array.from(document.querySelectorAll('a[href], button, input:not([type="hidden"]), select, [role="button"], [role="link"]'))
  .map(el => ({ el, r: el.getBoundingClientRect() }))
  .filter(o => o.r.width > 0 && o.r.height > 0 && (o.r.width < 24 || o.r.height < 24))
  .filter(o => getComputedStyle(o.el).display !== 'inline')  // inline text links are exempt
  .slice(0, 20)
  .map(o => (o.el.getAttribute('aria-label') || o.el.textContent || o.el.tagName).trim().substring(0, 40)
    + ' | ' + Math.round(o.r.width) + 'x' + Math.round(o.r.height))
  .join('\n') || 'No undersized non-inline targets'
```

### Focus not obscured (WCAG 2.2, 2.4.11) and motion (2.2.2)

Run when the combined result shows `stickyOrFixed` > 0, or when the page has
carousels. It focuses every visible focusable element, going down the page and then
back up, and checks whether another element covers all of it (2.4.11 fails only
when the focused element is *entirely* hidden; partly covered is allowed at AA). It
then watches carousels for 7 seconds to see whether they move by themselves, and
looks for a pause control (2.2.2 Pause, Stop, Hide).

```javascript
(async () => {
  const sel = 'a[href], button, input:not([type="hidden"]), select, textarea, [tabindex]:not([tabindex="-1"])';
  const els = Array.from(document.querySelectorAll(sel)).filter(el => {
    const r = el.getBoundingClientRect();
    return r.width > 0 && r.height > 0 && getComputedStyle(el).visibility !== 'hidden';
  });
  const res = { tested: 0, fullyObscured: [], partlyObscured: 0 };
  for (const list of [els, [...els].reverse()]) {
    for (const el of list) {
      el.focus();
      if (document.activeElement !== el) continue;
      res.tested++;
      const r = el.getBoundingClientRect();
      const pts = [[r.left + r.width / 2, r.top + r.height / 2], [r.left + 2, r.top + 2],
        [r.right - 2, r.top + 2], [r.left + 2, r.bottom - 2], [r.right - 2, r.bottom - 2]]
        .filter(([x, y]) => x >= 0 && y >= 0 && x < innerWidth && y < innerHeight);
      const covered = pts.filter(([x, y]) => {
        const t = document.elementFromPoint(x, y);
        return t && t !== el && !el.contains(t) && !t.contains(el);
      });
      if (pts.length && covered.length === pts.length) {
        const t = document.elementFromPoint(pts[0][0], pts[0][1]);
        res.fullyObscured.push((el.getAttribute('aria-label') || el.textContent || el.tagName)
          .trim().substring(0, 30) + ' <- ' + t.tagName + '.' + String(t.className).substring(0, 30));
      } else if (covered.length) res.partlyObscured++;
    }
  }
  if (document.activeElement) document.activeElement.blur();
  scrollTo(0, 0);
  res.fullyObscured = [...new Set(res.fullyObscured)].slice(0, 15);

  // Motion: carousels that move on their own, and pause controls
  const sliders = Array.from(document.querySelectorAll(
    '.tns-slider, .swiper-wrapper, .slick-track, .carousel-inner'));
  const pos = () => sliders.map(s => s.style.transform + '|' + s.style.left + '|' +
    ((s.querySelector('.active, .swiper-slide-active, .slick-active, .tns-slide-active') || {}).id || ''));
  const before = pos();
  await new Promise(r => setTimeout(r, 7000));
  const after = pos();
  res.carousels = sliders.length;
  res.autoAdvancing = before.filter((b, i) => b !== after[i]).length;
  res.pauseControls = Array.from(document.querySelectorAll('button, [role="button"]'))
    .filter(b => /pause|stop|play/i.test((b.getAttribute('aria-label') || '') + b.textContent))
    .map(b => (b.getAttribute('aria-label') || b.textContent).trim().substring(0, 30));
  return JSON.stringify(res);
})()
```

Report `fullyObscured` items as likely 2.4.11 failures (WCAG 2.2 readiness). Report
`autoAdvancing` > 0 with no `pauseControls` as a likely 2.2.2 failure (WCAG 2.0 A,
scored). Then press Tab a few times with the `computer` tool and zoom on the focused
element to confirm the focus indicator is visible (2.4.7).

### Comprehensive manual DOM checks (detailed version)

Returns full details including element identifiers, not just counts.

```javascript
const checks = {};
checks.htmlLang = document.documentElement.getAttribute('lang');
checks.headings = Array.from(document.querySelectorAll('h1,h2,h3,h4,h5,h6'))
  .map(h => h.tagName + ': ' + h.textContent.trim().substring(0, 60));
checks.skipLink = Array.from(document.querySelectorAll('a[href^="#"]')).slice(0, 5)
  .filter(a => /skip/i.test(a.textContent + (a.getAttribute('aria-label') || '')))
  .map(a => a.textContent.trim() + ' -> ' + a.getAttribute('href') + ' (target ' +
    (document.getElementById(decodeURIComponent(a.getAttribute('href').slice(1))) ? 'exists' : 'MISSING') + ')');
checks.mainLandmark = !!document.querySelector('main, [role="main"]');
checks.navCount = document.querySelectorAll('nav, [role="navigation"]').length;
checks.navsWithLabels = Array.from(document.querySelectorAll('nav, [role="navigation"]'))
  .map(n => n.getAttribute('aria-label') ||
    n.getAttribute('aria-labelledby') || 'NO LABEL');
checks.imagesWithoutAlt = Array.from(document.querySelectorAll('img'))
  .filter(i => !i.hasAttribute('alt'))
  .map(i => i.src.substring(i.src.lastIndexOf('/') + 1).substring(0, 50));
checks.imagesWithEmptyAlt = Array.from(document.querySelectorAll('img[alt=""]'))
  .map(i => i.src.substring(i.src.lastIndexOf('/') + 1).substring(0, 50));
checks.formInputsWithoutLabels = Array.from(
  document.querySelectorAll('input:not([type="hidden"]), select, textarea')
).filter(el => {
  const id = el.id;
  const hasLabel = id && document.querySelector('label[for="' + id + '"]');
  const hasAria = el.getAttribute('aria-label') || el.getAttribute('aria-labelledby');
  const wrapped = el.closest('label');
  return !hasLabel && !hasAria && !wrapped;
}).map(el => el.type + '#' + (el.id || el.className).substring(0, 40));
checks.externalLinksNoWarning = Array.from(
  document.querySelectorAll('a[target="_blank"]')
).filter(a => {
  const label = a.getAttribute('aria-label') || a.textContent || '';
  return !label.includes('new tab') && !label.includes('new window') &&
    !label.includes('external');
}).map(a => (a.textContent || '').trim().substring(0, 50) ||
  a.href.substring(0, 50)).slice(0, 15);
checks.positiveTabindex = Array.from(document.querySelectorAll('[tabindex]'))
  .filter(el => parseInt(el.getAttribute('tabindex')) > 0).length;
checks.autoplayMedia = document.querySelectorAll(
  'video[autoplay], audio[autoplay]').length;
JSON.stringify(checks, null, 2)
```

---

## Known Issues and Workarounds

### Content filter blocks on raw HTML
axe-core results include raw HTML snippets that may contain cookie data or session
tokens that trigger content safety filters. Always extract element selectors and
failure summaries rather than raw `node.html`.

### axe-core CDN blocked by Content Security Policy (CSP)

Many government sites enforce Content Security Policies that block third-party script
injection. Federal .gov domains (nist.gov, usgs.gov, etc.) and security-focused sites
commonly use strict `script-src` directives that do not include `cdnjs.cloudflare.com`.

**How it manifests:** Both CDN loads fail, and the combined audit script returns
`error: "CDN blocked: ..."` with an empty `violations` list and the manual checks
still filled in. It does not throw.

**What to do:**
1. Do NOT retry the CDN load on the same site — CSP applies to all pages on the domain
2. Switch to the Quick Scan Script (manual checks only) for the rest of the batch
3. Note prominently in the report that axe-core could not run and list unchecked items:
   - Color contrast ratios (WCAG 1.4.3)
   - ARIA attribute validation (WCAG 4.1.2 partial)
   - List structure violations (WCAG 1.3.1 partial)
   - Link-in-text-block contrast
   - Duplicate IDs
4. Suggest the user install the axe DevTools browser extension (by Deque) for full
   automated testing — it runs natively in DevTools and is not subject to CSP

**How to confirm CSP is the cause:** Use `read_console_messages` with pattern
`"content-security-policy|CSP|blocked|refused"` to check for violation messages.

**Sites known to block axe-core CDN:** nist.gov, census.gov, many federal .gov and
.mil domains, sites with strict `script-src 'self'` or nonce-based CSP directives.

### RGAA tags on best-practice rules (axe-core 4.11+)
axe-core 4.11 added the French RGAA standard to many rules, so some rules tagged
`best-practice` (for example `region`, `skip-link`) now also carry RGAA tags. Filter
by `wcag*` and `best-practice` tags as the scripts do; do not treat an RGAA tag as
a WCAG failure.

### Issue counts change when axe-core changes
Releases 4.11.1 to 4.14 fixed a number of false positives (notably in `target-size`).
A before/after diff that spans an axe-core upgrade can show "resolved" issues that
were never fixed. Compare runs made with the same `axeVersion`, or say in the diff
that the version changed.

### Large pages with mega-menus
Government sites with mega-menus produce very large axe results. The combined script
limits to essential fields. For deeper dives, use the single-page detail scripts.

### SPAs and dynamic content
axe-core audits the current DOM state. Note this in the report and suggest testing
after key interactions.

### Page navigation clears axe-core
When navigating to a new URL, the page context resets and axe-core must be reloaded.
The combined batch script handles this automatically with the `typeof axe` check.
Browser-level CDN caching means the reload is typically fast (~100ms).
