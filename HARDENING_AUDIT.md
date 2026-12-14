# Portfolio Hardening Audit

**Owner:** Md. Ikram Hossain  
**Audit date:** 14 December 2026  
**Live site:** https://ikramhossain.netlify.app/  
**Source repository:** https://github.com/ikram032/ikram-portfolio  
**Branch:** main

## Executive summary

The portfolio source was reviewed and a small hardening patch was committed. A Netlify access-control setting that required team SSO for every deploy was disabled so the portfolio can be viewed publicly. The home page now has expanded SEO and social metadata, stronger native form validation, and a guard against a second submit while a request is in progress.

This is a code and configuration audit, not a claim that every manual test has passed. Physical-device testing, live external-link clicks, real contact-message delivery, and a fresh PageSpeed Insights run still need evidence.

## Verified findings and fixes

| Finding | Severity | Status | Evidence / action |
|---|---|---|---|
| Netlify required team SSO for all deploys, blocking ordinary public visitors | Fix-now | Fixed | Netlify project access controls now report requiresSSOTeamLogin=false and requiresPassword=false. |
| Home page had title and description but no Open Graph / Twitter preview metadata or canonical URL | Fix-now | Fixed in source | Added author, robots, canonical, Open Graph title/description/type/url, and Twitter summary metadata in index.html. |
| Contact form required fields but accepted very short text values | Fix-now | Fixed in source | Added name minlength=2 / maxlength=80, email maxlength=254, and message minlength=10 / maxlength=5000. Browser-native required and email validation remain enabled. |
| A second submit event could be processed while the first request was still running | Fix-now | Fixed in source | Submit handler now returns immediately when the submit button is already disabled; button is disabled before the network request. |
| Netlify Forms integration is not enabled | Known limitation / architecture note | Not applicable | The current form posts to Web3Forms, not Netlify Forms. Netlify Forms being off is not itself a defect for this architecture. |
| No custom social-share image is present in the repository | Known limitation | Open | Social previews have title and description, but no og:image / twitter:image until a suitable image is created and deployed. |
| Google search visibility is not guaranteed immediately | Known limitation | Open | Search indexing and result appearance depend on crawler discovery and indexing; no ranking or indexing claim is made here. |
| Google Fonts requires an external network request | Known limitation | Open | Inter and JetBrains Mono are loaded from Google Fonts. Offline visitors may see fallback fonts. |
| Real-world browser/device behavior has not yet been independently confirmed | Manual verification | Open | Must be checked on a physical phone and a second browser/device. |
| Contact delivery and anti-spam behavior have not been verified end-to-end | Manual verification | Open | Submit a controlled test message and confirm receipt; test malformed input and rapid repeated submit. |

## Break-it test plan and honest results

The following checks are required before marking the audit fully complete. Do not mark a row passed until you personally run it and capture evidence.

| Test | Expected behavior | Result |
|---|---|---|
| Submit contact form empty | Browser blocks submission and identifies required fields | Not yet manually tested |
| Enter malformed email | Browser rejects invalid email format | Not yet manually tested |
| Enter one-character name / message shorter than 10 characters | Browser blocks submission based on minlength | Not yet manually tested |
| Enter valid-looking test data and submit once | One request is sent; success or a readable error is shown | Not yet end-to-end tested |
| Double-click / submit twice rapidly | Only one in-flight request is allowed by the client-side guard | Code guard added; manual test pending |
| Disconnect network during submit | Error message appears and submit button becomes available again | Not yet manually tested |
| Open in a second browser | Layout and links remain usable | Not yet manually tested |
| Open at mobile widths 360, 375, 390 and 430 px | No clipped content or unintended horizontal overflow; navigation remains reachable | Prior mobile CSS audit exists; fresh manual test pending |
| Click every navigation, CV, GitHub, LinkedIn, email, Calendly and project link | Each destination opens the intended page/action | Not yet manually tested |
| Test keyboard navigation | Focus indicator is visible and controls can be reached | Focus styles exist; manual test pending |

## SEO and social metadata

The home page source now includes:
- Descriptive page title: Md. Ikram Hossain | CSE Student & AI/ML Portfolio
- Meta description
- Author and robots directives
- Canonical URL
- Open Graph type, URL, title and description
- Twitter summary card, title and description

**Open item:** add a suitable original social preview image and og:image / twitter:image when one is ready.

## Speed check

**Tool:** Google PageSpeed Insights — https://pagespeed.web.dev/

**Target URL:** https://ikramhossain.netlify.app/

**Status:** Not yet run for this audit. Do not invent mobile/desktop performance scores. Run both Mobile and Desktop after the latest production deploy, then paste the report URLs and scores here.

## Evidence to attach

1. Screenshot of Netlify project access controls showing public access (SSO off and password off).
2. Screenshot of the updated page source or GitHub commit showing SEO tags and form validation changes.
3. PageSpeed Insights mobile report screenshot / URL.
4. PageSpeed Insights desktop report screenshot / URL.
5. Screenshot of empty-form validation.
6. Screenshot of malformed-email / too-short-input validation.
7. Screenshot of successful controlled test submission or the displayed failure message, plus confirmation of receipt if successful.
8. Mobile screenshot at one narrow viewport and one desktop screenshot.
9. Link-check notes listing any unavailable external destination.

## Change record

- Commit: b779c49fb10af97e86066b9e3d0d1881f2d374b7
- File changed: index.html
- Change: SEO metadata, stronger contact-field constraints, and duplicate in-flight submit guard.
- Netlify setting changed: public visitor access; SSO requirement disabled for all deploys.

## Review request

Please review the fix-now items and the remaining manual-test checklist. Record the reviewer's name, date, must-fix comments, and the action taken for each comment below.

| Reviewer | Date | Must-fix feedback | Resolution |
|---|---|---|---|
| Pending mentor / structured peer review | Pending | Pending | Pending |

## Submission status

**Code/config hardening:** completed for the findings listed above.  
**Full hardening sign-off:** pending manual browser/device tests, fresh PageSpeed reports, test-message delivery confirmation, evidence screenshots, and mentor/peer review.

## Deployment verification update — 14 December 2026

The production deployment check found that the latest source commit did not become live. Netlify created a production deploy record for the source update, but its state is **skipped** with the reason: **account credit usage exceeded**. The previously published production deploy remains the 11 December deployment. Therefore, the source changes are committed but are **not yet confirmed live**.

- Updated deployed-source repository: https://github.com/ikram032/ikramhossain
- Deployed-source commit: 82d6153708ed0c0f8885d2f36aff911ef201cadb
- Netlify skipped deploy: https://app.netlify.com/sites/d4b3a288-4464-4c8e-a7c4-85f369ad240f/deploys/6b1fb80c322790a2e036885c
- Current published deploy: https://app.netlify.com/sites/d4b3a288-4464-4c8e-a7c4-85f369ad240f/deploys/6b1c4cc540502e1bd58901ce

**Required next action:** after Netlify build/deploy credits are available, trigger a production deploy and verify the new title/meta tags and form behavior on the live URL. Until then, classify the SEO and form changes as fixed in source, not fixed on the live website.
