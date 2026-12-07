# UrbanFresh project handoff

Read this file first when starting a new chat. Keep it concise and update it with every material change so the next chat can continue safely.

## Current state

- Production site: `https://urbanfresh.in/`
- International site: `https://urbanfreshrice.com/` (live on GitHub Pages with HTTPS enforced)
- Repository: `sanjitchak/urbanfresh`, default branch `main`
- Local project: `/Users/Administrator/Downloads/RIce business/urbanfresh`
- SEO audit baseline: 30 HTML pages and 52 tests passing the expanded local audit as of 2026-09-12
- Search Console: service account has Full access; authenticated sitemap submission is working
- Deployment automation: SEO-relevant pushes to `main` wait for the live
  sitemap and IndexNow key, submit and verify the sitemap in Search Console,
  then notify IndexNow
- Monitoring: weekly GitHub quality checks and a combined Monday 09:00 AM IST
  Search Console collector/read-only dual-domain monitor; the evidence-gated
  monthly optimizer remains active on the first Monday at 10:00 AM IST

## Open items

- Ubersuggest API verified the project active on December 7 with November 30
  readings. Some keywords remain unstable; do not infer confirmed non-ranking.
  The next scheduled December 7 refresh is not yet reflected.
- Search Console evidence remains sparse. Wait for a full comparable data
  period before allowing the monthly loop to test any page change.
- Search Console must recrawl `rice-price-india.html` before its non-critical
  Dataset `license` warning can be confirmed as cleared.
- URL Inspection on 2026-08-10 reported 27 of 28 canonical sitemap pages as
  indexed. Only `pesticide-residue-free-raw-rice.html` remains pending Google
  recrawl after the internal-home-link and discovery-signal repair.

## Change history

### 2026-12-07 — Monthly SEO evidence review

- Final GSC November 7–December 4 versus October 10–November 6: 43/19 query-visible impressions, 1/0 clicks. rice-price-india.html / basmati rice rates / India MOBILE: 10/3 impressions, zero clicks, position 70.3/63.3333. Price page total 15/6 impressions, 1/0 clicks. Contact and client-proof have no reported query rows. Keep prior contact and price changes: weak sample cannot establish attributable harm or improvement. Both full 28-day windows available, but no page/query meets 100 impressions. Qualified leads unavailable. Reviewed deployment 6ea1c02d10c2f9a396a64e31a4af275b6ec312d0. No change - insufficient evidence. Next review 2027-01-04.
- Ubersuggest exact project verified active; November 30 rank readings and stored audit available. See ignored dated external-research.md for market-specific positions and unstable rows.
- Reporting only: one monthly-log row and this changelog. No content or discovery payload changed. Generator, local audit (30 domestic / 12 export pages), tests (52 domestic / 58 export), and diff check passed. Prepared for separate publication. Final commit, workflow, live verification and discovery results are recorded in ignored dated release-verification.md.

### 2026-11-02 — Monthly SEO review

- No change - insufficient evidence. Final GSC October 3–30 vs September 5–October 2: 21 vs 47 query-visible impressions, 0 vs 1 clicks. Contact and client-proof have no reported query rows. On rice-price-india.html, basmati rice rates / India mobile: 6 vs 15 impressions, zero clicks, average position 59.17 vs 60.73. Keep contact and price experiments; the sample cannot establish attributable improvement or harm. No page/query reached 100 impressions. Qualified leads unavailable. Reviewed deployed SHA 9e2b882b8131072ffd157c40f9c264dd97ab5b7f.
- Ubersuggest: India 0/18 in stored top-100 bucket; US, UK and UAE untracked. Project remains inactive; no fresh ranking or audit verified. Continue collecting first-party evidence.
- Reporting only: one monthly log row; detailed evidence and release status in ignored reports/seo-improver/2026-11-02/. No page or discovery payload changed. Generator, SEO audit, unit tests and diff check passed. Prepared for separate publication; workflow, live and submission results are recorded in the dated release-verification.md.


### 2026-10-05 — Monthly SEO review retained existing pages

- Decision: `No change - insufficient evidence`. GSC final September 5–October 2 versus August 8–September 4: 47/47 query-visible impressions, 1/0 clicks. Contact has no reported rows in either period; country/device baseline unavailable. Price page has 24/15 impressions, zero clicks. Exact basmati rice rates / rice-price-india.html / India MOBILE: 15/4 impressions, zero clicks, position 60.7333/43.5.
- Keep prior contact and price experiments: weak samples and intervening site changes prevent attributable rollback despite price-query position worsening. Both full 28-day windows are available, but no page/query meets the 100-impression threshold. September 21 proof-page repair has only 12 days within the final-data window and no reported query rows, so its performance is not yet evaluable. Qualified leads/RFQs are unavailable, not zero.
- Stored India bucket 0/18 top 100 through September 23 with 14 unstable rows; audit 100/100 on 29 pages. Ubersuggest API reads succeeded, but projects are inactive due to user inactivity and rankings are stale; do not claim October refresh. Restore project freshness through account-owner review; this run
  did not reactivate projects, change settings or trigger audits.
- Appended exactly one domain/date row to `seo/monthly-log.csv` and saved
  separate first-party dimensions, monthly review and `external-research.md`
  under ignored `reports/seo-improver/2026-10-05/`.
- Reviewed deployed SHA `3ce75adc099d7282b59527e7d8cc81d61309e154`. No page, claim, layout,
  navigation, form, URL or discovery payload changed. Generator, 30-page
  audit, all 52 tests and `git diff --check` passed without generated drift.
  A separate `Monthly SEO:` reporting commit is prepared for publication.
  Final validation, push, workflow and live results are recorded in the dated
  ignored `release-verification.md`; unchanged discovery files are verified
  without resubmission. Next monthly review: 2026-11-02.

### 2026-09-21 — Proof-page content repair

- Added a source-grounded buyer checklist below the three existing videos on
  `client-proof.html`, addressing the low-text-content audit finding while
  preserving the video-first layout and equal-size client-loading players.
- Kept domestic and export copy distinct. Export links now guide buyers to the
  existing private-label, packing, documentation and residue-testing pages.
- Changed only the proof-page generator/output and its sitemap modification
  date. No unsupported shipment, capacity, certification or commercial claim
  was added. Ranking recovery and external audit-score recovery are unverified.
- Both SEO audits and all 52 domestic / 58 export tests passed. Rendered checks
  at 390 and 1440 px found no horizontal overflow and retained three players.
  The user approved publication and the existing discovery workflow.
  Release verification is recorded in the dated external SEO snapshot.


### 2026-09-12 — Client proof page simplified

- Removed the explanatory intro, hosting note, confidentiality paragraph and
  evidence-boundary copy from the client proof page.
- Reduced the page to a short title, the factory video and two clearly labelled
  client-loading videos.
- Set both loading players to matching two-column 16:9 cards on desktop, with
  the same single-column 16:9 treatment on mobile.

### 2026-09-12 — Factory and client-loading Wistia proof page

- Added a dedicated `client-proof.html` page with the existing factory video
  and owner-supplied 10 MT and 125 MT client-loading footage, all delivered as
  Wistia embeds rather than repository-hosted MP4 files.
- Linked the proof page from the homepage comparison and shared footer, added
  it to the keyword map and XML sitemap, and built responsive portrait and
  landscape player layouts.
- Kept the evidence claims bounded to what the videos show; the page does not
  infer buyer identity, product specification, destination, shipment route,
  commercial terms or direct-versus-merchant export status.
- Rebuilt all generated pages and passed the 30-page SEO audit, all 52 tests
  and `git diff --check`.

### 2026-09-08 — Rajesh Industries legal name and complete mill address added

- Identified Rajesh Industries as the legal name under which the mill operates,
  while retaining UrbanFresh as the customer-facing brand.
- Published the complete owner-supplied Karnal address in the shared footer,
  contact page and homepage location panel, and added `legalName` plus the exact
  address to Organization structured data on every indexable page.
- Rebuilt all generated pages and added regression coverage for the sitewide
  legal name, visible address and structured data. The separate noindex thank-you
  page was updated explicitly so it does not retain the former address.
- Passed the 29-page SEO audit, all 49 tests and `git diff --check`. Headless
  Chrome contact-page renders at 390 px confirmed the expanded address remains
  readable in the mobile contact layout.
- Released website commit `3586d0a` to `main`. GitHub Pages, SEO quality and
  discovery workflows succeeded; live homepage and contact-page bytes matched
  the repository and exposed the exact legal name, visible address and
  Organization structured data.

### 2026-09-07 — Wistia mill video added to the homepage hero

- Added owner-supplied Wistia media `lxjkrtdi02` as a muted, looping,
  cover-fit background behind the domestic homepage hero copy.
- Preserved the existing first-party mill photograph underneath the player so
  it remains the fallback before load, after a video failure and for users who
  prefer reduced motion. Loaded Wistia only on the homepage.
- Strengthened the responsive gradient overlay and kept the headline, copy and
  CTAs above the video. Real Chrome QA confirmed the player reached `playing`,
  retained zero horizontal overflow at a true 390 px viewport and rendered
  cleanly at 1440 px.
- Rebuilt all pages, passed the 29-page SEO audit, all 47 tests and
  `git diff --check`.

### 2026-09-07 — Monthly SEO review retained existing pages

- Decision: `No change - insufficient evidence`. Search Console final
  August 8–September 4 versus July 11–August 7 reported 47 versus
  47 query-visible impressions and zero clicks. No page/query sample
  reached the 100-impression threshold; prior changes remain unevaluable.
- Kept the contact and price-page experiments. Contact has no reported rows;
  price-page impressions are 15 versus 3. India-mobile `basmati rice rates`
  has only 4 versus 1 impressions (positions 43.5 versus 37), insufficient
  for an attributable rollback.
- Authenticated Ubersuggest API verified the exact domain project. India
  desktop remains 0/18 top 100 (September 2); audit 100/100 on 28 pages.
  US, UK and UAE are untracked in this project.
- Appended one review row to `seo/monthly-log.csv`; saved first-party exact
  dimensions, external API research and the decision in ignored
  `reports/seo-improver/2026-09-07/`. No content or discovery file changed.
- Generator, 29-page audit and all 45 tests passed with no generated drift.
  Reviewed deployed SHA `f66bd3d963adebf5064ac6fe1111f18cb8d5db00`; its
  Pages, quality and discovery workflows succeeded. This reporting change is
  prepared for a separate `Monthly SEO:` commit; final push/live results are
  recorded in the dated ignored `release-verification.md`. Unchanged sitemap
  and IndexNow payloads are not resubmitted. Keep collecting comparable data.

### 2026-09-02 — U.S. FDA and export-friendly advantages added

- Expanded the homepage mill comparison with explicit U.S. FDA registration
  and export-friendly buyer-support rows on both the domestic and international
  websites.
- Described U.S. FDA registration as an available mill record subject to
  current-copy and scope verification; did not use the misleading phrase
  `FDA approved`.
- Rebuilt all generated pages and passed the 29-page SEO audit, all 45 tests
  and `git diff --check`.

### 2026-09-02 — Aggressive mill-advantage comparison added

- Added a prominent homepage section led by `Don’t settle for a mill that
  leaves your order to guesswork.` and a five-row UrbanFresh-versus-ordinary-
  sourcing comparison covering automation, process control, buying discipline,
  proof and accountability.
- Kept the competitive language forceful without naming another mill or
  publishing an unsupported universal competitor claim. The owner-confirmed
  fully automated facility, connected production stages, first-party mill
  photography and mill-side review remain the proof points.
- Added a responsive desktop comparison table and mobile card treatment, bumped
  the shared stylesheet cache key and rebuilt all generated pages.
- Added regression coverage and passed all 45 tests, the 29-page SEO audit and
  `git diff --check`. Browser QA at 320, 390, 768 and 1440 px confirmed five
  comparison rows, full-width mobile CTA, 48 px target height and no horizontal
  overflow.

### 2026-08-27 — Fully automated production facility claim added sitewide

- Added the owner-confirmed statement `Our production facility is fully
  automated.` to the shared footer so it appears on all 29 domestic HTML
  pages, including the static thank-you page.
- Reinforced the claim in the shared top bar and on the homepage, About,
  Infrastructure and product-page facility copy without changing the site's
  domestic-market positioning.
- Rebuilt all generated pages and refreshed sitemap modification dates. Added
  regression coverage that requires the exact statement on every HTML page.
- Passed all 43 tests, the 29-page SEO audit and `git diff --check`. Browser QA
  on the homepage and Infrastructure page at 320, 390 and 1440 px found no
  horizontal overflow and confirmed the claim remained visible.
- Published commit `6ba8aeb`; Pages run `33058960364`, SEO quality run
  `33058961537` and Search Console/IndexNow run `33058961528` succeeded. A
  cache-busted production check confirmed the exact claim on all 29 live HTML
  routes.

### 2026-08-11 — Sitewide contrast and interaction repair

- Applied the repository's Impeccable interface-design guidance, preserving the
  Mill Sample Book identity while repairing verified accessibility defects.
- Replaced low-contrast WhatsApp, gold-number and dark-panel text colors with
  accessible OKLCH roles; added a dual-color keyboard focus indicator.
- Raised shared navigation, breadcrumb, text, footer and compact-button targets
  to 44 px, and replaced the article callout's prohibited 5 px side stripe with
  a full border and restrained top rule.
- Audited all 29 domestic and 11 international pages at 320, 390, 768, 1070 and
  1440 px. Across 200 page/viewport cases there were no contrast failures,
  document overflow, clipped content, broken eager images, H1 errors or
  container-alignment drift; only intentionally hidden anti-spam fields were
  excluded from visible target/position checks.
- Rebuilt the generated pages, bumped the stylesheet cache key, added regression
  assertions and passed all 41 domestic tests plus `git diff --check`.
- Published UI commit `095231b`; Pages run `31451485868`, SEO quality run
  `31451486482` and Search Console/IndexNow run `31451486510` succeeded. The
  cache-busted live homepage references `20260811-2`, and the production
  stylesheet matches the repository byte-for-byte.

### 2026-08-11 — Direct-email subject standardized

- Changed the prefilled subject on every direct email link to exactly
  `Rice quote`, with no domestic or international qualifier.
- Kept the form, WhatsApp actions, recipients and SMTP delivery unchanged.

### 2026-08-11 — Full responsive UI audit and linked-checklist repair

- Audited every one of the 29 domestic and 11 international HTML pages at
  390px mobile and 1440px desktop widths. All pages retained one visible H1,
  valid images, working responsive navigation and no document-level horizontal
  overflow; the two wide domestic data tables remain intentionally scrollable.
- Repaired linked checklist sentences on the domestic homepage. The former
  two-column grid treated every inline link as a new grid item, splitting one
  sentence into narrow fragments; the check marker is now positioned
  independently so text and links wrap as one readable line flow.
- Added regression coverage for linked checklist copy and bumped the shared CSS
  cache key so the repaired layout replaces cached production styles.

### 2026-08-11 — Secondary direct email added to domestic contact details

- Added `sanjit@urbanfreshrice.com` to the contact-page details, sitewide
  footer and Organization structured data.
- Kept the quote form and WhatsApp in their existing primary desktop and
  mobile positions. Form delivery, buyer confirmation, SMTP configuration and
  the notification recipient were not changed.

### 2026-08-10 — Weekly collection consolidated into Codex

- Diagnosed the Monday LaunchAgent's repeated failure. macOS System Policy
  first denied `xpcproxy` access to its log and then denied `zsh` access to the
  repository itself because the project is under the protected `Downloads`
  folder.
- Consolidated the Search Console collectors into the existing read-only Codex
  monitor and moved it to Monday 09:00. It now regenerates both dated reports
  before monitoring, so it no longer depends on a background process that
  cannot read the workspace. Disabled the superseded LaunchAgent and updated
  both mirrored recovery packs.
- The same read-only weekly monitor found 27 of 28 domestic sitemap URLs now
  indexed with no canonical or crawler regression. Only the residue-controlled
  Raw Rice page remains discovered but not indexed.

### 2026-08-08 — Canonical discovery signals repaired

- Audited all 28 canonical sitemap URLs through the Search Console URL
  Inspection API. Twenty-four were submitted and indexed with matching Google
  and user canonicals; four were discovered or unknown to Google, with no
  robots, fetch or conflicting-canonical block reported.
- Replaced every generated and static internal home link to `index.html` with
  the canonical `/` URL, including the noindex thank-you page, so navigation
  no longer creates an unnecessary alternative-homepage signal.
- Added direct homepage context links to the pending Sugandha and
  residue-controlled Raw Rice pages while retaining the existing prominent
  Infrastructure and Quote links.
- Extended the SEO audit and regression suite to reject future internal
  `index.html` home links. The generator, 29-page audit, all 38 tests and
  `git diff --check` passed.
- Published commit `99b69c6`; Pages run `31248127794`, SEO quality run
  `31248128284` and Search Console/IndexNow run `31248128273` succeeded. The
  five checked live pages matched the repository byte-for-byte, and Search
  Console recorded the sitemap submission at `2026-08-08T08:19:41.144Z`.
- Google accepted priority-crawl requests for all four pending canonical URLs,
  and the `Discovered – currently not indexed` validation started on
  2026-08-08. Indexing remains a Google recrawl decision and is not yet
  claimed complete.

### 2026-08-03 — Monthly SEO review held for insufficient evidence

- Google Search Console's complete 2026-07-04 to 2026-07-31 period contained
  23 impressions and 0 clicks across reported query/page rows, while the
  preceding 28-day comparison contained no rows. The prior contact-page change
  remains unevaluable and was kept; the rice-price experiment is not due for
  review until 2026-08-12.
- The exact `urbanfresh.in` Ubersuggest project estimated 0 of 18 India-desktop
  tracked keywords in the top 100 and retained a 100/100 audit across 29
  successful pages. These estimates were kept separate from Search Console.
- Recorded one `No change - insufficient evidence` row in
  `seo/monthly-log.csv`. No page content, URL, navigation, form, sitemap or
  IndexNow file changed, so no discovery resubmission is warranted. Reviewed
  production deployment `72b40eabd1020cc1a8f202541cf95daadea710a1`.
- Rebuilt the 29-page site and passed the SEO audit, all 37 tests and
  `git diff --check`. Continue collecting data until a full comparable period
  and meaningful page/query sample exist.

### 2026-07-29 — Dataset license warning corrected

- Added a versioned, visible UrbanFresh data-use notice to the dated rice-price
  dataset instead of assigning a broad third-party reuse license.
- Added the matching Google-supported `license` CreativeWork object and
  `isAccessibleForFree` flag to the generated `Dataset` JSON-LD.
- Extended the local SEO audit and regression tests to reject future Dataset
  markup that omits a license.
- Rebuilt all 29 pages; the expanded SEO audit, all 37 tests, dry-run sitemap
  and IndexNow checks, and `git diff --check` passed.
- Published commit `4868feb`; Pages run `30443878938`, SEO quality run
  `30443879649` and Search Console/IndexNow run `30443879615` succeeded. The
  live price page matched the repository byte-for-byte and exposed the
  versioned license object and visible terms.

### 2026-07-29 — Domestic quote form connected to Hostinger SMTP

- Added a required business-email field to the domestic quote form and
  connected it to the existing shared Hostinger PHP mailer before the Google
  Sheets backup.
- The mailer sends the complete lead to `sanjit@growonlinetoday.com` and a
  branded confirmation containing the submitted brief to the buyer. WhatsApp
  remains the visible fallback if email delivery fails.
- Added regression coverage for the required email field, email-first delivery,
  Sheets fallback ordering and WhatsApp follow-up details.

### 2026-07-28 — SEO schedules backed up for hardware recovery

- Added a mirrored, secret-free recovery pack that inventories every domestic
  and international SEO schedule and preserves the exact Codex weekly-monitor
  and monthly-optimizer specifications with portable path placeholders.
- Documented clean-machine recovery, including the domestic repo's single
  two-domain macOS LaunchAgent, current-project Codex recreation, and the
  encrypted GitHub secret that must be restored separately after a repository
  transfer.
- Kept the existing Monday 09:00 IST technical checks cloud-hosted while
  excluding private Search Console report data and credentials from the
  repository. Added regression coverage for schedule completeness, path
  portability and credential exclusion.
- Existing active local and Codex schedules were preserved and not duplicated.
- Published the privacy-safe recovery state through commit `05b626c`; SEO
  quality run `30310979149` and Pages run `30310978240` succeeded. A manually
  triggered domestic report artifact from the superseded workflow was
  permanently deleted, GitHub confirmed zero remaining artifacts for that run,
  and the current workflow list contains no cloud report uploader.

### 2026-07-26 — Crawl structure and automatic SEO guardrails prepared

- Added a truthful local image entry for every one of the 28 public sitemap
  URLs and matching `BreadcrumbList` structured data to all 27 generated pages
  that show visible breadcrumbs.
- Added homepage and sitewide contextual links to the basmati-manufacturer,
  overseas-supply and merchant-exporter pages so no indexable landing page is
  orphaned.
- Expanded `seo/keyword-map.csv` from 16 to all 28 indexable sitemap URLs with
  distinct, page-specific buyer intents and conversion actions.
- Extended the local audit and regression tests to reject sitemap/canonical
  drift, missing image entries, orphan pages, incomplete keyword coverage and
  duplicate primary intents.
- Ignored generated weekly report folders so the scheduled measurement job
  cannot dirty the publishing branch; the existing 2026-07-21 report and
  rankings files remained byte-for-byte unchanged.
- Removed the render-blocking Google Fonts CSS `@import`, added direct
  stylesheet loading with Google Fonts preconnects, and preloaded each public
  page's exact existing CSS hero WebP at high priority without changing page
  content or layout. Focused tests protect the font and hero-preload contract.
- Added the separately implemented IndexNow deployment handoff and weekly
  GitHub quality workflow; the dry run validated all 28 canonical page URLs.
- Raised evidence thresholds in the local SEO improver to 100 impressions for
  page-change opportunities and 50 impressions for cannibalization checks, so
  small or noisy samples cannot trigger automated content suggestions.
- Rebuilt all generated pages; the 29-page SEO audit, all 30 unit tests,
  rendered 390/1440 px checks and `git diff --check` passed.
- Published commit `890ada9`. GitHub Pages run `30185516493`, weekly-quality
  run `30185516936` and discovery run `30185516886` succeeded. The live sitemap
  matched the repository byte-for-byte, Search Console recorded the submission
  at `2026-07-26T03:03:12.265Z`, and IndexNow accepted all 28 canonical URLs
  with HTTP 202.

### 2026-07-26 — Desktop WhatsApp floating icon added

- Replaced the desktop “Quote on WhatsApp” text pill with a compact, circular
  WhatsApp icon linked to the existing prefilled mill chat.
- Preserved the existing mobile bottom CTA and hid the floating icon at the
  mobile breakpoint to avoid duplicate or overlapping controls.
- Rebuilt all 29 pages and verified the rendered 60 px control at desktop width;
  the SEO audit, all 16 unit tests and `git diff --check` passed.
- Published commit `5a9952d`; GitHub Pages deployment `30169545097` and Search
  Console sitemap workflow `30169545375` succeeded. Live desktop QA confirmed
  the new stylesheet, circular icon and prefilled domestic quote link.

### 2026-07-25 — Separate international buyer site wired in

- Added `urbanfreshrice.com` to the Organization entity references, global
  navigation and footer while keeping `urbanfresh.in` focused on domestic India
  sales.
- Added contextual international-site links only on the existing exporter and
  merchant-exporter landing pages.
- Added reciprocal hreflang for the genuine About-page pair and an audit map so
  broken declarations fail local validation.
- Extended the weekly SEO runner to collect both domain properties and added a
  `domain` column to the monthly experiment log.
- Reinstalled the existing Monday 09:00 local schedule with the dual-domain
  runner; the LaunchAgent passed `plutil` validation and loaded successfully.
- Search Console now reports the earlier Product-snippet issue as Passed with
  zero invalid items; the prior open warning is closed.
- Deployed commit `488c06c`; the GitHub Pages and domestic Search Console
  sitemap workflows succeeded. Live checks confirmed the navigation/footer
  links, contextual export link and reciprocal About-page hreflang.

### 2026-07-22 — First-party mill photography integrated

- Added optimized WebP photographs of the processing plant, mill office and RI-marked chimney supplied by the mill team.
- Replaced generic imagery in prominent homepage and About-page proof areas, and added a captioned photographed-at-our-mill gallery to the Infrastructure page.
- Added descriptive image alt text and truthful Organization, AboutPage and WebPage image references without changing product or capacity claims.
- Validated all 29 pages, all 14 unit tests, desktop and mobile layouts, image loading, mobile CTAs and zero browser console errors.
- Deployed the photo integration as commit `b4aa295`; GitHub Pages and the Search Console sitemap workflow succeeded, and the live pages plus all three image assets returned HTTP 200.

### 2026-07-22 — Product snippets schema correction deployed

- Confirmed in Search Console that all five current invalid items are rice entries nested in the homepage catalogue.
- Removed unsupported Product-rich-result declarations site-wide instead of inventing `offers`, `review`, or `aggregateRating` data.
- Preserved truthful Organization, WebSite, ItemList, ItemPage, Thing, CollectionPage and FAQ structured data.
- Added an audit rule and unit tests that reject any future `Product` node missing Google-required offer, review or aggregate-rating data.
- Merged PR #7 as commit `67c9fb2`; verified the live sitemap submission and live homepage/product-page JSON-LD, then started Search Console fix validation.

### 2026-07-21 — Persistent cross-chat handoff added

- Added this changelog as the canonical starting point for new chats.
- Added root `AGENTS.md` instructions requiring agents and automations to read and maintain the handoff.
- Recorded the Search Console Product snippets warning as an unresolved item.

### 2026-07-18 — Automatic Search Console submission deployed

- Added stable sitemap `<lastmod>` handling and the authenticated `scripts/submit_sitemap.py` workflow.
- Stored `GSC_CREDENTIALS_JSON` as an encrypted GitHub Actions secret; no credential was committed.
- Upgraded the Search Console automation account from Restricted to Full and verified a real sitemap submission.
- Merged PR #5 as commit `d075d79`; the first GitHub Actions submission run completed successfully.
- Updated the monthly SEO automation to verify the live sitemap and Search Console record after a successful push.

### 2026-07-17 — Business-profile links added

- Added the UrbanFresh LinkedIn company page and Google Business Profile links to the generated site and deployed them through GitHub.

### 2026-07-15 — SEO measurement loop configured

- Configured the free local SEO improver with Google Search Console reporting, CSV fallback, technical auditing, monthly logging, and Ubersuggest research guidance.
- Established the rule of at most one evidence-backed content change per monthly run; no mass pages, invented claims, purchased links, or automatic outreach.

## Standard verification commands

```bash
python3 scripts/seo_audit.py
python3 -m unittest discover -s tests -v
git diff --check
python3 scripts/submit_sitemap.py --wait-for-live --verify
```

The final command changes external Search Console state and should run only after a successful SEO-relevant deployment.
