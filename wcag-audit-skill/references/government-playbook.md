# Government Playbook: from audit findings to a compliance plan

For city, county, state agency, special district and other public-entity websites.
An audit score alone does not tell a government what to do next. This playbook turns
findings into the four things a public entity needs before its deadline: which rules
apply, what is in scope, who has to fix each thing, and in what order.

Read `legal-and-standards.md` for the dates and exceptions. Nothing here is legal
advice; the entity's attorney decides how the rule applies to it.

## 1. Entity profile (settle before reporting)

Work out, from the conversation or the site itself, and ask one short question only
if it changes the answer:

| Question | Why it matters |
|---|---|
| What kind of entity? (state agency, city, county, special district, school district, public university, court) | Special district governments get the later Title II date whatever their size. |
| Population? | 50,000 or more: April 26, 2027. Under 50,000: April 26, 2028. Use the entity's own 2020 Census population. An entity with no Census population of its own (a city police department, a county library, a state university) uses the population of the government it is part of; ADA.gov's state university example implies the same for state agencies, which would put them in the 2027 group, but it does not say so outright, so confirm with the ADA Information Line. Independent school districts use the 2022 Small Area Income and Poverty Estimates. People served, employees and enrollment do not count. |
| Does it receive HHS funding? (health department, clinics, human services, many state agencies) | HHS Section 504 rule also applies: May 11, 2027 for 15 or more employees. |
| Does the state have its own digital accessibility law? | Some do, and they can be stricter or already in force. See section 8. |

State the profile in one line at the top of every government report, for example:
"City, population about 290,000: ADA Title II web rule applies, compliance date
April 26, 2027 (checked Dec 2026)."

## 2. What is in scope

The Title II rule covers web content and mobile apps the entity **provides or makes
available, directly or through contractual, licensing or other arrangements**. For
planning, that means:

- The main website and every sub-site and subdomain (department sites, libraries,
  transit, utilities, police, courts, campaign microsites).
- Vendor-hosted services the public is sent to: payments, permits, licensing,
  records requests, job applications, agenda and meeting portals, recreation
  sign-ups, GIS and open-data portals, 311, surveys, chat, emergency alert sign-up.
- Documents posted online (PDF, Word, Excel, PowerPoint), subject to the exception
  for older documents no longer used to apply for or take part in a service.
- Video and audio (captions; audio description for prerecorded video).
- Mobile apps the entity publishes or tells residents to use.
- Social media posts made after the compliance date.

## 3. Choosing pages: services first

Residents experience a government site as tasks. Sample the pages people must use to
get a service before sampling by department. Combine with WCAG-EM 2.0 (one page per
template).

**City or county**
1. Home page, search results, contact page, accessibility statement
2. Pay (utility bill, tax, ticket) and its hand-off to the payment vendor
3. Apply or register (permits, licenses, jobs, recreation programs)
4. Report a problem or request a service (311, potholes, records requests)
5. Public meetings: agendas, minutes, video, how to comment
6. Emergency and safety information (alerts, snow or storm updates, closures)
7. Transit, parks, library landing pages; a news item; an events page

**State agency**
1. Agency home page, search, contact, accessibility statement
2. The top online services (benefits, licensing and renewals, tax filing, vital
   records, unemployment, business registration)
3. Sign-in or account creation for those services
4. Forms library and the most downloaded forms
5. Public notices, rulemaking and meeting pages
6. Data or map portal; a news release

If the entity has analytics, the 20 most-visited pages are a better list than any
guess. Say which services the sample covers and which it leaves out.

## 4. Inventories the audit builds

The combined audit script returns `manual.gov` for every page. Across a batch, merge
them into these inventories (deduplicate by host):

| Inventory | From | Why a government needs it |
|---|---|---|
| **Third-party services** | `serviceHosts`, `formHosts`, `embedHosts` | Each host is a vendor or another agency. The entity stays responsible for content it provides through a contract. This becomes the vendor follow-up list. |
| **Sister sites** | `sisterSites` (hosts on the same domain) | Subdomains and related sites that need their own audit. |
| **Documents** | `docLinks` (count), detailed script for the list | PDFs and Office files need separate checks. Sort into: still used to apply for or take part in a service (must conform), current notices and reports (must conform if posted after the date), older reference material (possible exception). |
| **Media** | `media`, `autoplayMedia` | Captions and audio description have to be checked by a person. |
| **Widgets** | `widgetHosts` | Chat, translation, CAPTCHA and overlay tools. Each adds controls the entity did not build but residents must use. |
| **Accessibility statement** | `a11yStatement` | Whether residents can find how to report a barrier or ask for help. |

Label every host by what it appears to be (payment processor, agenda portal, maps)
only when the page makes that clear; otherwise list the host and the link text that
led to it. Do not guess vendor names.

## 5. Who fixes it: owner for every finding

Give each finding one owner, so the report can be handed out by team:

| Owner | Typical findings | How it gets fixed |
|---|---|---|
| **Template / CMS vendor** | Skip link, landmarks, header and footer contrast, menu keyboard behavior, carousel controls, search field label, focus styles | One change by the CMS vendor or web team fixes every page. Highest return. |
| **Content editors** | Image alt text, heading order, link text ("click here"), tables pasted from Word, new PDFs | Training plus a publishing checklist. Recurs unless editors change habits. |
| **Third-party vendor** | Anything inside a vendor-hosted page or embed | Written request to the vendor, then contract terms at renewal. |
| **Developers / IT** | Custom applications and forms, sign-in, maps | Ticket in the team's backlog with the failing element and criterion. |
| **Document owners** | PDFs and Office files | Remediate, replace with a web page, or archive. |
| **Communications / video** | Captions, audio description, social posts | Captioning workflow for meetings and videos. |

## 6. Priority

Rank by who is blocked from what, not by raw count:

- **P1: blocks a service.** Critical or serious findings on a page from the
  service-first list (a payment form field with no label, a permit application that
  can't be used by keyboard). Also anything in emergency information.
- **P2: template-level.** Any finding that repeats on 80% or more of pages. One fix,
  whole-site effect.
- **P3: page-level content.** Alt text, headings and link text on individual pages.
- **P4: readiness.** WCAG 2.2-only items and best practices.

Within a priority, do third-party items early: vendors take the longest.

## 7. What to deliver

**Readiness report** (a document; lead with the answer):
1. Entity profile line and the deadline that applies, with days remaining
2. Where things stand in three sentences: average score, number of P1 blockers,
   number of third-party services that need vendor follow-up
3. P1 blockers, each with the service affected, the fix and the owner
4. Template fixes (P2), listed once
5. Third-party service inventory with what was and was not testable
6. Document and media inventory, with the exception question flagged for counsel
7. Accessibility statement check (below)
8. Plan: work backwards from the compliance date in phases (now: P1 and vendor
   letters; next: template fixes and editor training; then: documents and page
   content; before the date: re-audit and manual testing with assistive technology)
9. What this audit did not cover (manual keyboard and screen reader testing, mobile
   apps, signed-in pages, embedded vendor content, documents)

**Leadership summary** (half a page): deadline, top three risks stated as services
residents can't use, what decisions are needed (budget, vendor contracts, staffing),
and the trend if a previous audit exists.

**Tracking sheet**: the Mode 4 sheets plus Owner, Priority, Service affected,
Vendor, Possible exception, and Target date columns, and one sheet each for the
third-party and document inventories.

**Vendor request** (one per vendor, drafted for the user to send): name the product
and the pages where residents reach it; state that the entity is covered by the ADA
Title II web rule with WCAG 2.1 AA as the standard and give its compliance date; ask
for a current Accessibility Conformance Report (VPAT) against WCAG 2.1 AA, a list of
known issues with dates for fixes, and a contact; list the specific failures found,
if the vendor page could be audited. Keep it factual and short. Do not send it;
the user sends it.

**Procurement checklist** (for new purchases and renewals): require WCAG 2.1 AA
conformance in the contract, an Accessibility Conformance Report before purchase, a
demonstration with keyboard and screen reader, a fix timeline for reported defects,
and the right to test. Suggest the entity's attorney and procurement office write
the actual terms.

## 8. Accessibility statement check

The DOJ rule does not require a statement, but one is how residents report barriers,
and some state laws require one. Open the `a11yStatement` link if found and check:

- It is linked from every page (usually the footer)
- It names the standard the entity is working toward (WCAG 2.1 AA)
- It gives a way to report a barrier and to request information in another format:
  phone, email or form, and ideally TTY or relay
- It names a responsible office (often the ADA coordinator)
- It has a date and is not years old
- It does not claim full compliance the audit contradicts

If no statement is found, recommend adding one as a P2 item.

## 9. State laws

Federal rules are the floor. Some states add their own requirements for state
agencies, and a few for local governments too. Two examples (confirm current text
with the state before relying on it):

- **Colorado** (HB21-1110 and later amendments; rules from the Office of Information
  Technology): applies to state and local government, uses WCAG 2.1 AA, and treats
  inaccessible government digital content as a state civil rights matter. Already in
  force, ahead of the federal dates.
- **California** (Government Code 7405 and related provisions): state entities
  follow Section 508 standards, with certification duties for state agency websites.

For any other state, check the state's IT or accessibility office and the state
policy list on section508.gov, and say in the report that state requirements were
or were not checked.

## 10. Wording rules for government reports

- Never write that a site "is compliant" or "passes ADA". Write what was tested and
  found: "no WCAG 2.1 AA failures were found by automated checks on these 10 pages".
- Separate three things every time: confirmed failures, items needing manual review,
  and things not tested.
- Describe impact in terms of residents and services ("a screen reader user can't
  tell which field is the account number"), then give the criterion number.
- Give dates as dates, with when they were last checked.
- Exceptions, undue burden and "minimal impact" are legal judgments. Flag the
  question; leave the answer to counsel.

## Links

- ADA.gov web rule fact sheet and first steps: https://www.ada.gov/resources/web-rule-first-steps/
- ADA.gov small entity compliance guide: https://www.ada.gov/resources/small-entity-compliance-guide/
- Section508.gov state policy list: https://www.section508.gov/manage/laws-and-policies/state/
- Colorado OIT accessibility law page: https://oit.colorado.gov/accessibility-law
- Accessibility Conformance Report (VPAT) templates: https://www.itic.org/policy/accessibility/vpat
- W3C guidance on accessibility statements: https://www.w3.org/WAI/planning/statements/
- ADA.gov fact sheet on the rule: https://www.ada.gov/resources/2024-03-08-web-rule/
- ADA Information Line: https://www.ada.gov/infoline/
