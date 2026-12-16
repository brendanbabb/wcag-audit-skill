# Legal Deadlines, Standards Status and Resources

Last checked: December 2026. Deadlines and drafts change. Before quoting a date in a
report, re-check ada.gov or the Federal Register, and say in the report when it was
last checked. This is not legal advice: point people to their own counsel for
questions about their organization's obligations.

## U.S. legal requirements (what the audit standard should be)

### ADA Title II: state and local governments (DOJ rule, April 2024)

- **Technical standard:** WCAG 2.1 Level A and AA. Not WCAG 2.2.
- **Compliance dates, as extended by DOJ's Interim Final Rule of April 20, 2026**
  (91 FR 20902):
  | Public entity | Original date | Current date |
  |---|---|---|
  | Total population 50,000 or more | April 24, 2026 | **April 26, 2027** |
  | Population under 50,000, and all special district governments | April 26, 2027 | **April 26, 2028** |
- The rule covers websites, web content and mobile apps a public entity provides
  directly or through contracts, licenses or other arrangements (vendor portals,
  payment sites, permitting systems, GIS viewers, e-filing, PDFs).
- **The extension does not pause the underlying obligation.** Title II's general
  nondiscrimination and effective-communication duties apply now, so complaints and
  lawsuits about inaccessible content can be brought before the compliance date.
- DOJ took public comments on the extension through June 22, 2026. Further change
  (another extension, or a revision of the rule) is possible; check ada.gov.

**The rule's five exceptions** (each has conditions; content that does not meet
them must conform):
1. **Archived web content**: made before the compliance date, kept only for
   reference, research or recordkeeping, not changed since archiving, and kept in
   a clearly marked archive area.
2. **Preexisting conventional electronic documents** (PDFs, Word, Excel, PowerPoint)
   posted before the compliance date, unless still used to apply for, access or
   take part in a service, program or activity.
3. **Content posted by third parties** (for example, public comments), unless the
   third party is posting on the entity's behalf under a contract or arrangement.
4. **Individualized, password-protected documents** about a specific person,
   property or account (for example, a utility bill or tax statement).
5. **Preexisting social media posts** made before the compliance date.

When an audit finds issues in content that may fall under an exception, flag it as
"possible exception: verify" rather than dropping it.

**Other provisions that are legal judgments, not audit findings** (flag the
question, leave the answer to the entity's attorney):
- **Conforming alternate versions** (a separate accessible copy) are allowed only
  when technical or legal limitations make it impossible to fix the content itself.
  A text-only or "accessible version" link does not excuse an inaccessible main page.
- **Fundamental alteration or undue burden**: the entity must still give access some
  other way to the greatest extent possible.
- **Minimal impact**: technical nonconformance may be excused only if the entity can
  show it does not affect people's ability to use the content with substantially
  equivalent ease.
- **Third-party vendors**: content a vendor provides for the entity under a contract
  is the entity's responsibility. The third-party exception covers only content
  posted by members of the public and others not acting for the entity.

**Population** for the compliance date is the entity's 2020 Census population, or
its parent government's if it has none. See `government-playbook.md` section 1.

### State laws

Some states have their own digital accessibility laws that are already in force or
go further (for example Colorado's HB21-1110, which covers state and local
government). See `government-playbook.md` section 9.

### Section 504: recipients of HHS funding (HHS rule, May 2024)

- **Technical standard:** WCAG 2.1 Level A and AA.
- **Compliance dates, as extended by HHS's Interim Final Rule of May 2026**
  (91 FR, May 11, 2026):
  | Recipient | Original date | Current date |
  |---|---|---|
  | 15 or more employees | May 11, 2026 | **May 11, 2027** |
  | Fewer than 15 employees | May 10, 2027 | **May 10, 2028** |
- Matters for city health departments, clinics and anything else funded through
  HHS: they are covered by both Title II and Section 504.

### Section 508: federal agencies

- Uses the Revised 508 Standards, which incorporate WCAG 2.0 A and AA. Federal
  sites often block axe-core injection with strict CSP (see the skill's CSP section).

## Which WCAG version to audit against

| Version | Status (Dec 2026) | Use in this skill |
|---|---|---|
| WCAG 2.1 AA | W3C Recommendation; the standard in the DOJ and HHS rules | **Default audit standard.** Score and pass/fail use only 2.0 + 2.1 A/AA rules. |
| WCAG 2.2 AA | W3C Recommendation (Oct 2023); approved as **ISO/IEC 40500:2025** in Oct 2025 | Report as a separate "WCAG 2.2 readiness" section. Not counted in the score. |
| WCAG 3.0 | W3C Working Draft (latest Sept 2026). Requirements and conformance model still changing. Does not replace or deprecate WCAG 2. | Do not audit against it. Mention only if asked. |

WCAG 2.2 is backward compatible with 2.1 except that **4.1.1 Parsing** was removed
(treated as always satisfied for HTML). Content that meets 2.2 AA also meets 2.1 AA.
Recommending 2.2 is a good forward-looking practice, but say clearly that the legal
minimum in the U.S. rules above is 2.1 AA.

## Methodology resources

- **WCAG-EM 2.0** (W3C Group Note, July 2026): the W3C evaluation methodology for
  choosing which pages to sample, how to define scope, and how to report conformance
  for a whole site. Now also covers apps and other digital products. Batch mode
  sampling follows its approach.
- **ACT Rules Format 1.1** (W3C Recommendation, Feb 2026): the format behind the
  test rules that axe-core and other tools implement, so results are consistent
  across tools.
- **axe-core** (Deque, open source): latest release 4.14.1. From 4.11 on, some
  rules carry RGAA (French standard) tags alongside `best-practice`.

## Links

- ADA Title II web rule and updates: https://www.ada.gov/title-ii-web-rule/
- ADA.gov first steps for the web rule: https://www.ada.gov/resources/web-rule-first-steps/
- ADA.gov fact sheet: https://www.ada.gov/resources/2024-03-08-web-rule/
- ADA.gov small entity compliance guide: https://www.ada.gov/resources/small-entity-compliance-guide/
- DOJ 2026 interim final rule (PDF): https://www.ada.gov/assets/pdfs/2026-ifr.pdf
- DOJ extension (Federal Register, Apr 20, 2026): https://www.federalregister.gov/documents/2026/04/20/2026-07663/extension-of-compliance-dates-for-nondiscrimination-on-the-basis-of-disability-accessibility-of-web
- HHS Section 504 extension (Federal Register, May 11, 2026): https://www.federalregister.gov/documents/2026/05/11/2026-09266/extension-of-compliance-dates-for-nondiscrimination-on-the-basis-of-disability-accessibility-of-web
- WCAG 2.2 quick reference: https://www.w3.org/WAI/WCAG22/quickref/
- WCAG 2.1 quick reference: https://www.w3.org/WAI/WCAG21/quickref/
- What's new in WCAG 2.2: https://www.w3.org/WAI/standards-guidelines/wcag/new-in-22/
- ISO/IEC 40500:2025 (free): https://www.iso.org/standard/91029.html
- WCAG 3 introduction and status: https://www.w3.org/WAI/WCAG3/
- WCAG-EM overview: https://www.w3.org/WAI/test-evaluate/conformance/wcag-em/
- axe-core releases: https://github.com/dequelabs/axe-core/releases
- axe-core rule list and tags: https://github.com/dequelabs/axe-core/blob/develop/doc/rule-descriptions.md
- WebAIM contrast checker: https://webaim.org/resources/contrastchecker/
