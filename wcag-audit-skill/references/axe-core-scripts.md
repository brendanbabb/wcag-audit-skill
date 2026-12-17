# axe-core Injection Scripts

These scripts are designed to be run via `javascript_tool` in Claude in Chrome.
The primary design goal is **minimizing tool calls** — each script is self-contained
and does not require follow-up "check if done" calls.

**Running async scripts:** scripts written as `(async () => { ... })()` return a
Promise. In current Claude in Chrome, `javascript_tool` only waits for it when the
call is prefixed with `await`:

```
await (async () => { ... })()
```

Without `await` the tool returns `{}`. The combined script also saves its result on
`window.__wcagAudit`, so after an empty `{}` you can read that variable instead of
running the scan again.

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
  //   'legal'         -> WCAG 2.0/2.1 A/AA: counts toward the score (DOJ/HHS standard)
  //   'wcag22'        -> only tagged WCAG 2.2: reported as readiness, not scored
  //   'best-practice' -> neither: reported, scored only as minor guidance
  const LEGAL = ['wcag2a', 'wcag2aa', 'wcag21a', 'wcag21aa'];
  const bucket = tags =>
    tags.some(t => LEGAL.includes(t)) ? 'legal'
    : tags.some(t => t === 'wcag22a' || t === 'wcag22aa') ? 'wcag22'
    : 'best-practice';
  const slim = v => ({
    id: v.id, impact: v.impact, nodes: v.nodes.length, help: v.help, bucket: bucket(v.tags),
    // success criteria only, e.g. "1.4.3" (axe 4.11+ also adds RGAA tags; ignore them)
    sc: v.tags.filter(t => /^wcag\d{3,4}$/.test(t))
      .map(t => t.slice(4).replace(/^(\d)(\d)(\d+)$/, '$1.$2.$3')),
    first: v.nodes[0] ? v.nodes[0].target.join(' ').substring(0, 80) : ''
  });

  // Step 3: Run manual DOM checks (no CDN needed, always runs)
  const manualChecks = () => {
    const q = s => Array.from(document.querySelectorAll(s));
    const name = el => ((el.getAttribute('aria-label') || '') + ' ' + (el.textContent || '')).trim();
    const host = u => { try { return new URL(u, location.href).hostname.replace(/^www\./, ''); } catch (e) { return ''; } };
    const here = location.hostname.replace(/^www\./, '');
    const levels = q('h1,h2,h3,h4,h5,h6').map(h => +h.tagName[1]);
    const fields = q('input, select, textarea').filter(el =>
      !['hidden', 'submit', 'button', 'reset', 'image'].includes(el.type));
    const frames = q('iframe');
    const links = q('a[href]');
    const uniq = a => [...new Set(a.filter(Boolean))];
    return {
      // Structure
      htmlLang: document.documentElement.getAttribute('lang'),
      h1: levels.includes(1),
      headings: levels.join(''),
      headingSkips: levels.filter((l, i) => i > 0 && l - levels[i - 1] > 1).length,
      // any early link that says "skip" and points to an id on this page; the href may be
      // "#main" or "path/page.php#main" (Revize interior pages use the second form)
      skipLink: links.slice(0, 8).some(a => /skip/i.test(name(a)) && a.hash.length > 1
        && a.pathname === location.pathname
        && !!document.getElementById(decodeURIComponent(a.hash.slice(1)))),
      mainLandmark: !!document.querySelector('main, [role="main"]'),
      navCount: q('nav, [role="navigation"]').length,
      navsLabeled: q('nav, [role="navigation"]')
        .filter(n => n.getAttribute('aria-label') || n.getAttribute('aria-labelledby')).length,
      // Images, forms, links
      imgsNoAlt: q('img').filter(i => !i.hasAttribute('alt')).length,
      imgsEmptyAlt: q('img[alt=""]').length,
      formFields: fields.length,
      formsNoLabel: fields.filter(el =>
        !(el.id && document.querySelector('label[for="' + CSS.escape(el.id) + '"]'))
        && !el.getAttribute('aria-label') && !el.getAttribute('aria-labelledby')
        && !el.getAttribute('title') && !el.closest('label')).length,
      autocompleteMissing: fields.filter(el => !el.getAttribute('autocomplete')
        && el.type !== 'search' && (['email', 'tel'].includes(el.type)
        || /name|e-?mail|phone|address|zip|postal/i.test((el.name || '') + ' ' + (el.id || '')))).length,
      vagueLinks: links.filter(a =>
        /^(click here|here|read more|learn more|more|more info|details|view|link)\.?$/i.test(name(a))).length,
      extLinksNoWarn: q('a[target="_blank"]').filter(a => !/new (tab|window)|external/i.test(name(a))).length,
      // Keyboard
      positiveTabindex: q('[tabindex]').filter(el => parseInt(el.getAttribute('tabindex')) > 0).length,
      clickableNotFocusable: q('[onclick], [role="button"], [role="link"]').filter(el =>
        !el.matches('a[href], button, input, select, textarea, summary, [tabindex], body, html')
        && !el.closest('a[href], button')).length,
      // Zoom and reflow (at the current window width)
      zoomBlocked: /user-scalable\s*=\s*(no|0)|maximum-scale\s*=\s*(1(\.0+)?|0?\.\d+)\s*(,|$)/i
        .test((document.querySelector('meta[name="viewport"]') || {}).content || ''),
      hOverflowPx: Math.max(0, document.documentElement.scrollWidth - document.documentElement.clientWidth),
      // Media and embedded content
      autoplayMedia: q('video[autoplay], audio[autoplay]').length,
      media: q('video, audio').length + frames.filter(f => /youtube|youtu\.be|vimeo/i.test(f.src)).length,
      iframes: frames.length,
      iframesNoTitle: frames.filter(f => !f.getAttribute('title') && !f.getAttribute('aria-label')
        && f.getBoundingClientRect().width > 1 && f.getBoundingClientRect().height > 1
        && getComputedStyle(f).visibility !== 'hidden').length,
      // WCAG 2.2 signals (candidates for review, not verdicts)
      stickyOrFixed: q('header, nav, div, aside, footer')
        .filter(el => ['fixed', 'sticky'].includes(getComputedStyle(el).position)).length,
      passwordPasteBlocked: q('input[type="password"]').filter(i => i.getAttribute('onpaste')).length,
      draggable: q('[draggable="true"]').length,
      // Government inventory (see references/government-playbook.md)
      gov: {
        docLinks: links.filter(a => /\.(pdf|docx?|xlsx?|pptx?)([?#]|$)/i.test(a.getAttribute('href'))).length,
        a11yStatement: uniq(links.filter(a => /accessib|ada\b|section 508/i.test(name(a)))
          .map(a => a.href)).slice(0, 3),
        embedHosts: uniq(frames.map(f => host(f.src)).filter(h => h && h !== here)).slice(0, 10),
        sisterSites: uniq(links.map(a => host(a.href)).filter(h => h && h !== here
          && h.split('.').slice(-2).join('.') === here.split('.').slice(-2).join('.'))).slice(0, 15),
        formHosts: uniq(q('form[action]').map(f => host(f.action)).filter(h => h && h !== here)).slice(0, 10),
        serviceHosts: uniq(links.filter(a => host(a.href) && host(a.href) !== here
          && /\b(pay|apply|permit|licens|regist|report|request|schedul|bid|job|career|agenda|meeting|court|tax|utilit|bill|records?)/i.test(name(a)))
          .map(a => host(a.href))).slice(0, 15),
        widgetHosts: uniq(q('script[src]').map(s => host(s.src))
          .filter(h => h && h !== here && /translate|chat|userway|accessibe|audioeye|equalweb|recite|monsido|siteimprove|granicus|civic|zendesk|intercom|tawk|livechat|recaptcha|hcaptcha/i.test(h))).slice(0, 10)
      }
    };
  };

  // Step 4: Return combined results as compact JSON (also kept on window.__wcagAudit)
  return window.__wcagAudit = JSON.stringify({
    url: location.href,
    title: document.title,
    width: innerWidth,
    axeVersion: typeof axe !== 'undefined' ? axe.version : null,
    error: axeResults ? null : (axeError || 'axe-core unavailable'),
    violations: axeResults ? axeResults.violations.map(slim) : [],
    incomplete: axeResults ? axeResults.incomplete.map(v => v.id + ':' + v.nodes.length) : null,
    passes: axeResults ? axeResults.passes.length : null,
    manual: manualChecks()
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

**Why this works in one call:** the script waits internally for axe-core to load and
for the scan to finish, so no separate "wait" or "check if done" call is needed
(remember the `await` prefix, above).

**What the result holds:**
- `violations[]`: `id`, `impact`, `nodes` (count), `help`, `bucket`, `sc` (success
  criteria such as `1.4.3`), and `first` (selector of the first failing element).
- `incomplete[]`: `rule:count` pairs axe could not decide. Needs manual review.
- `manual`: the DOM checks. How each maps to a WCAG criterion, a severity and a
  bucket is in the "Manual check mapping" table in SKILL.md.
- `manual.gov`: the government inventory (document links, accessibility statement
  links, and third-party hosts for embeds, forms, service links and widgets). Used by
  the government readiness mode; see `government-playbook.md`.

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
It is the same `manualChecks` function as the combined script and is synchronous, so
it needs no `await`.

```javascript
(() => {
  const manualChecks = () => {
    const q = s => Array.from(document.querySelectorAll(s));
    const name = el => ((el.getAttribute('aria-label') || '') + ' ' + (el.textContent || '')).trim();
    const host = u => { try { return new URL(u, location.href).hostname.replace(/^www\./, ''); } catch (e) { return ''; } };
    const here = location.hostname.replace(/^www\./, '');
    const levels = q('h1,h2,h3,h4,h5,h6').map(h => +h.tagName[1]);
    const fields = q('input, select, textarea').filter(el =>
      !['hidden', 'submit', 'button', 'reset', 'image'].includes(el.type));
    const frames = q('iframe');
    const links = q('a[href]');
    const uniq = a => [...new Set(a.filter(Boolean))];
    return {
      // Structure
      htmlLang: document.documentElement.getAttribute('lang'),
      h1: levels.includes(1),
      headings: levels.join(''),
      headingSkips: levels.filter((l, i) => i > 0 && l - levels[i - 1] > 1).length,
      // any early link that says "skip" and points to an id on this page; the href may be
      // "#main" or "path/page.php#main" (Revize interior pages use the second form)
      skipLink: links.slice(0, 8).some(a => /skip/i.test(name(a)) && a.hash.length > 1
        && a.pathname === location.pathname
        && !!document.getElementById(decodeURIComponent(a.hash.slice(1)))),
      mainLandmark: !!document.querySelector('main, [role="main"]'),
      navCount: q('nav, [role="navigation"]').length,
      navsLabeled: q('nav, [role="navigation"]')
        .filter(n => n.getAttribute('aria-label') || n.getAttribute('aria-labelledby')).length,
      // Images, forms, links
      imgsNoAlt: q('img').filter(i => !i.hasAttribute('alt')).length,
      imgsEmptyAlt: q('img[alt=""]').length,
      formFields: fields.length,
      formsNoLabel: fields.filter(el =>
        !(el.id && document.querySelector('label[for="' + CSS.escape(el.id) + '"]'))
        && !el.getAttribute('aria-label') && !el.getAttribute('aria-labelledby')
        && !el.getAttribute('title') && !el.closest('label')).length,
      autocompleteMissing: fields.filter(el => !el.getAttribute('autocomplete')
        && el.type !== 'search' && (['email', 'tel'].includes(el.type)
        || /name|e-?mail|phone|address|zip|postal/i.test((el.name || '') + ' ' + (el.id || '')))).length,
      vagueLinks: links.filter(a =>
        /^(click here|here|read more|learn more|more|more info|details|view|link)\.?$/i.test(name(a))).length,
      extLinksNoWarn: q('a[target="_blank"]').filter(a => !/new (tab|window)|external/i.test(name(a))).length,
      // Keyboard
      positiveTabindex: q('[tabindex]').filter(el => parseInt(el.getAttribute('tabindex')) > 0).length,
      clickableNotFocusable: q('[onclick], [role="button"], [role="link"]').filter(el =>
        !el.matches('a[href], button, input, select, textarea, summary, [tabindex], body, html')
        && !el.closest('a[href], button')).length,
      // Zoom and reflow (at the current window width)
      zoomBlocked: /user-scalable\s*=\s*(no|0)|maximum-scale\s*=\s*(1(\.0+)?|0?\.\d+)\s*(,|$)/i
        .test((document.querySelector('meta[name="viewport"]') || {}).content || ''),
      hOverflowPx: Math.max(0, document.documentElement.scrollWidth - document.documentElement.clientWidth),
      // Media and embedded content
      autoplayMedia: q('video[autoplay], audio[autoplay]').length,
      media: q('video, audio').length + frames.filter(f => /youtube|youtu\.be|vimeo/i.test(f.src)).length,
      iframes: frames.length,
      iframesNoTitle: frames.filter(f => !f.getAttribute('title') && !f.getAttribute('aria-label')
        && f.getBoundingClientRect().width > 1 && f.getBoundingClientRect().height > 1
        && getComputedStyle(f).visibility !== 'hidden').length,
      // WCAG 2.2 signals (candidates for review, not verdicts)
      stickyOrFixed: q('header, nav, div, aside, footer')
        .filter(el => ['fixed', 'sticky'].includes(getComputedStyle(el).position)).length,
      passwordPasteBlocked: q('input[type="password"]').filter(i => i.getAttribute('onpaste')).length,
      draggable: q('[draggable="true"]').length,
      // Government inventory (see references/government-playbook.md)
      gov: {
        docLinks: links.filter(a => /\.(pdf|docx?|xlsx?|pptx?)([?#]|$)/i.test(a.getAttribute('href'))).length,
        a11yStatement: uniq(links.filter(a => /accessib|ada\b|section 508/i.test(name(a)))
          .map(a => a.href)).slice(0, 3),
        embedHosts: uniq(frames.map(f => host(f.src)).filter(h => h && h !== here)).slice(0, 10),
        sisterSites: uniq(links.map(a => host(a.href)).filter(h => h && h !== here
          && h.split('.').slice(-2).join('.') === here.split('.').slice(-2).join('.'))).slice(0, 15),
        formHosts: uniq(q('form[action]').map(f => host(f.action)).filter(h => h && h !== here)).slice(0, 10),
        serviceHosts: uniq(links.filter(a => host(a.href) && host(a.href) !== here
          && /\b(pay|apply|permit|licens|regist|report|request|schedul|bid|job|career|agenda|meeting|court|tax|utilit|bill|records?)/i.test(name(a)))
          .map(a => host(a.href))).slice(0, 15),
        widgetHosts: uniq(q('script[src]').map(s => host(s.src))
          .filter(h => h && h !== here && /translate|chat|userway|accessibe|audioeye|equalweb|recite|monsido|siteimprove|granicus|civic|zendesk|intercom|tawk|livechat|recaptcha|hcaptcha/i.test(h))).slice(0, 10)
      }
    };
  };
  return JSON.stringify({ url: location.href, title: document.title, width: innerWidth,
    manual: manualChecks() });
})()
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

### Text spacing and reflow (WCAG 2.1: 1.4.12 and 1.4.10)

Two WCAG 2.1 AA criteria that axe-core does not test and government sites often
fail. One call (prefix with `await`):

- **Text spacing:** applies the spacing values from 1.4.12 and lists text containers
  that become clipped. Icon fonts are ignored.
- **Reflow:** loads the same page in a hidden 320 px wide frame, the width 1.4.10
  specifies, and reports sideways overflow and the elements causing it. If the site
  forbids framing itself, `tested` is false: say reflow was not tested and suggest a
  manual check at 400% zoom.

```javascript
(async () => {
  const res = {};

  // 1.4.12 Text spacing: apply the WCAG spacing values, report text that becomes clipped
  const clipped = () => new Set(Array.from(document.querySelectorAll('body *')).filter(el => {
    if (el.clientHeight < 8 || !el.textContent.trim()) return false;
    const cs = getComputedStyle(el), hid = v => v === 'hidden' || v === 'clip';
    // icon fonts hold ligature text ("pets", "gavel") that is not real text
    if (/icon|awesome|symbols|glyph/i.test(cs.fontFamily + ' ' + el.className) ||
      el.getAttribute('aria-hidden') === 'true') return false;
    return (hid(cs.overflowY) && el.scrollHeight > el.clientHeight + 2)
      || (hid(cs.overflowX) && el.scrollWidth > el.clientWidth + 2);
  }));
  const before = clipped();
  const st = document.createElement('style');
  st.textContent = '*{line-height:1.5!important;letter-spacing:.12em!important;' +
    'word-spacing:.16em!important}p{margin-bottom:2em!important}';
  document.head.appendChild(st);
  await new Promise(r => setTimeout(r, 300));
  const label = el => el.tagName.toLowerCase() + (el.id ? '#' + el.id : '') +
    (el.className && el.className.baseVal === undefined ? '.' + String(el.className).trim().split(/\s+/).slice(0, 2).join('.') : '') +
    ' "' + el.textContent.trim().replace(/\s+/g, ' ').substring(0, 30) + '"';
  const newly = [...clipped()].filter(el => !before.has(el));
  // keep the innermost offenders only
  res.textSpacingClipped = newly.filter(el => !newly.some(o => o !== el && el.contains(o)))
    .slice(0, 12).map(label);
  st.remove();

  // 1.4.10 Reflow: load this page in a 320px-wide same-origin frame and look for sideways scroll
  res.reflow = await new Promise(resolve => {
    const f = document.createElement('iframe');
    f.style.cssText = 'position:absolute;left:-9999px;top:0;width:320px;height:900px;border:0';
    f.setAttribute('aria-hidden', 'true');
    const done = v => { f.remove(); resolve(v); };
    const timer = setTimeout(() => done({ tested: false, why: 'frame did not load in 12s' }), 12000);
    f.onload = () => setTimeout(() => {
      clearTimeout(timer);
      try {
        const d = f.contentDocument, root = d.documentElement;
        const over = Math.max(root.scrollWidth, d.body.scrollWidth) - 320;
        const wide = Array.from(d.querySelectorAll('body *')).filter(el => {
          const r = el.getBoundingClientRect();
          if (r.width < 1 || r.height < 1 || r.right <= 324) return false;
          // ignore content inside its own horizontal scroller or clipped container
          for (let p = el.parentElement; p && p !== d.body; p = p.parentElement) {
            if (/auto|scroll|hidden|clip/.test(getComputedStyle(p).overflowX)) return false;
          }
          return true;
        });
        done({ tested: true, widthTested: 320, overflowPx: Math.max(0, over),
          offenders: over <= 0 ? [] : wide.filter(el => !wide.some(o => o !== el && o.contains(el)))
            .slice(0, 8).map(el => el.tagName.toLowerCase() + (el.id ? '#' + el.id : '') + '.' +
              String(el.className.baseVal === undefined ? el.className : '').trim().split(/\s+/).slice(0, 2).join('.') +
              ' ' + Math.round(el.getBoundingClientRect().width) + 'px') });
      } catch (e) { done({ tested: false, why: 'frame blocked: ' + e.message }); }
    }, 1500);
    f.src = location.href;
    document.body.appendChild(f);
  });
  return JSON.stringify(res);
})()
```

Report `textSpacingClipped` items as likely 1.4.12 failures (moderate, legal bucket)
after a quick look: zoom on one to confirm text is cut off. Report
`reflow.overflowPx` > 0 as a likely 1.4.10 failure (serious, legal bucket) and name
the offenders. Data tables, maps and diagrams that need two dimensions are exempt.

### Contrast review helper (1.4.3 items axe could not decide)

When `incomplete` includes `color-contrast`, this groups those elements by reason and
color, finds the nearest solid backing color behind the text, and estimates the ratio
against it. Synchronous; reads `window.__axeResults`.

```javascript
(() => {
  const r = window.__axeResults;
  const cc = r && r.incomplete.find(v => v.id === 'color-contrast');
  if (!cc) return 'No contrast items need review';
  const seen = {};
  cc.nodes.forEach(n => {
    const d = (n.any[0] && n.any[0].data) || {};
    const el = document.querySelector(n.target[n.target.length - 1]);
    if (!el) return;
    const cs = getComputedStyle(el), b = el.getBoundingClientRect();
    // nearest ancestor background color, if any (a solid backing makes the photo irrelevant)
    let bg = '';
    for (let p = el; p && !bg; p = p.parentElement) {
      const c = getComputedStyle(p).backgroundColor;
      if (c && !/rgba\(.*, 0\)|transparent/.test(c)) bg = c;
    }
    // rough ratio against that backing color (ignores transparency: treat as an estimate)
    const lum = c => { const m = (c.match(/[\d.]+/g) || []).slice(0, 3).map(v => { v /= 255;
      return v <= 0.03928 ? v / 12.92 : Math.pow((v + 0.055) / 1.055, 2.4); });
      return 0.2126 * m[0] + 0.7152 * m[1] + 0.0722 * m[2]; };
    const l1 = lum(cs.color), l2 = bg ? lum(bg) : null;
    const est = bg ? Math.round((Math.max(l1, l2) + 0.05) / (Math.min(l1, l2) + 0.05) * 10) / 10 : null;
    const key = (d.messageKey || '?') + '|' + cs.color + '|' + bg + '|' + cs.fontSize;
    (seen[key] = seen[key] || { why: d.messageKey, color: cs.color, nearestBg: bg || 'none',
      estRatio: est, font: cs.fontSize + '/' + cs.fontWeight, shadow: cs.textShadow !== 'none', count: 0,
      example: el.textContent.trim().substring(0, 30),
      rect: [b.left, b.top, b.right, b.bottom].map(Math.round) }).count++;
  });
  return JSON.stringify(Object.values(seen).slice(0, 15));
})()
```

How to read it:
- `nearestBg` solid (or mostly opaque) with `estRatio` at or above 4.5 (3 for text
  of 24 px, or 18.66 px bold): report as "likely passes, backing color present".
- `nearestBg: "none"` or `estRatio` below the threshold: zoom on `rect` with the
  `computer` tool and judge the text against the photo or gradient behind it. Report
  as a likely 1.4.3 failure only when the text is visibly hard to read on some part
  of the image; otherwise leave it as "needs manual review".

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
checks.skipLink = Array.from(document.querySelectorAll('a[href]')).slice(0, 8)
  .filter(a => /skip/i.test(a.textContent + (a.getAttribute('aria-label') || '')) && a.hash.length > 1)
  .map(a => a.textContent.trim() + ' -> ' + a.hash + ' (target ' +
    (document.getElementById(decodeURIComponent(a.hash.slice(1))) ? 'exists' : 'MISSING') + ')');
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
  document.querySelectorAll('input, select, textarea')
).filter(el => !['hidden', 'submit', 'button', 'reset', 'image'].includes(el.type)
  && !el.getAttribute('title')).filter(el => {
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
checks.vagueLinks = Array.from(document.querySelectorAll('a[href]'))
  .filter(a => /^(click here|here|read more|learn more|more|more info|details|view|link)\.?$/i
    .test(((a.getAttribute('aria-label') || '') + ' ' + a.textContent).trim()))
  .map(a => a.textContent.trim() + ' -> ' + a.getAttribute('href').substring(0, 60)).slice(0, 15);
checks.documentLinks = Array.from(document.querySelectorAll('a[href]'))
  .filter(a => /\.(pdf|docx?|xlsx?|pptx?)([?#]|$)/i.test(a.getAttribute('href')))
  .map(a => a.textContent.trim().substring(0, 40) + ' -> ' + a.getAttribute('href').substring(0, 80)).slice(0, 25);
checks.clickableNotFocusable = Array.from(
  document.querySelectorAll('[onclick], [role="button"], [role="link"]'))
  .filter(el => !el.matches('a[href], button, input, select, textarea, summary, [tabindex], body, html')
    && !el.closest('a[href], button'))
  .map(el => el.tagName + ': ' + el.textContent.trim().substring(0, 40)).slice(0, 15);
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

**Sites known to block axe-core CDN:** nist.gov, census.gov, alaska.gov, many federal .gov and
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

### Embedded third-party content is not scanned
axe-core only reaches frames it can inject into. Content in cross-origin iframes
(chat, maps, agenda portals, payment forms) is not tested by this scan. The hosts
are listed in `manual.gov.embedHosts`; open the frame's own URL in a tab to audit it,
and name any unaudited embeds in the report.

### Accessibility overlay widgets
If `manual.gov.widgetHosts` shows an overlay (UserWay, accessiBe, AudioEye,
EqualWeb and similar), say so neutrally in the report: the audit tests the page's own
code, the DOJ rule measures conformance to WCAG 2.1 AA, and an overlay does not
change the findings above. Do not test with the overlay's modes switched on.

### Auditing many same-site pages in one call
On a site that lets its own pages be framed (muni.org does), a batch can run without
navigating: from one page, load each same-origin URL in an off-screen 1366 px wide
iframe, run the combined script inside it with `frame.contentWindow.eval(...)`, then
narrow the frame to 320 px to measure reflow. Start the loop without `await`, keep
results on `window.__batch`, and poll it. Ten pages took three tool calls this way.
Return hosts and paths only: output containing query strings is blocked.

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
