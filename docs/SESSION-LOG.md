# Session log

Newest first. One entry per working session: what changed, what state it is in, and what
the next person has to decide. If you are returning cold, read the top entry, then
[EVIDENCE.md](EVIDENCE.md), then [../CLAUDE.md](../CLAUDE.md).

---

## 2027-01-01: new supporting line, business card, and one-pager

**State: LIVE on `main`.** Home hero line is now "Technology can do almost anything. I
focus on what it can do for you." The card carries the short form, "I focus on what it can
do for you." Both are shown at https://inlandcustomtech.com/print/ (public, noindex, not in the
nav or sitemap). Print PDFs are in `print/`, HTML sources in `print/source/`. The
one-pager was rebuilt from the home page wording; the Dec 30 flyer file is not in this repo.

---

## 2026-12-08: Claude, GitHub, Cloudflare diagram page

**State: LIVE on `main`.** New page at `site/diagrams/claude-github-cloudflare/index.html`
(https://inlandcustomtech.com/diagrams/claude-github-cloudflare/). Three tier cards
(Claude builds, GitHub stores, Cloudflare ships), each with bullets and a one-line
summary. Reuses `services/service.css`; page-specific styles are inline. Not linked from
the nav or home page yet, and there is no `/diagrams/` index page. The same diagram is
figure 07 in gu-27/knowledge/figures.

---

## 2026-10-22: shipped to production

**State: LIVE. `pathway` merged into `main` (fast-forward at `881d16e`) and deployed to
production at <https://inland-custom-tech.pages.dev>.** John approved it.

At John's request the preview link was removed: all eight `pathway` preview deployments
were deleted with `wrangler pages deployment delete`, so pathway.inland-custom-tech.pages.dev
and every per-deploy hash URL now return 404. The git branch `pathway` still exists and
is fully merged.

Still open, unchanged: the startup line and PENDING JOHN comments on the service pages,
Dependable HVAC, naming pro teams, naming client sites, and whether to keep Explain.
inlandcustomtech.com is still not registered.

---

## 2026-10-22: nudged toward a document

**State: still on `pathway`, preview redeployed, not merged.**

John asked for it to feel "more like a document" so it does not read as a webpage. He
likes the rounded edges. Every section on the home page and the service pages is now a
rounded paper page on a stone desk, with running heads ("Inland Custom Tech" left, page
number or "Overview · 2026" or "Your path" right). The strip and close are rounded
graphite pages. The paper/stone alternation is gone; CLAUDE.md "Section rhythm" is
rewritten to match. Small change to revert if John dislikes it: the DOCUMENT block in
index.html and the matching block in service.css.

Added the same day: an **In this issue** contents list on the cover (`nav.toc`, right
column under a smaller C mark; under the buttons on phones). Four rows jump to #who,
#path, #about, #contact, and their page numbers match the running heads. If a section is
added, update both the `data-page` counts and this list. The global `nav{}` rule leaks
into `.toc`, so `.toc` resets display, margin, and font on purpose.

---

## 2026-10-21 (last): Design step and Areas of expertise

**State: still on `pathway`, preview redeployed, not merged.**

- People & Culture now has five steps like Technology: Evaluate, Plan, **Design**,
  Implement, Sustain. New page `site/services/design.html` (no example section).
  `culture-design` is in `PATH_STEPS`, in Enterprise's `PATH_ON`, and has copy for all
  four personas.
- About's "Selected work" list became an **Areas of expertise** grid spanning the full
  width under the bio: interactive audio design, patent development, dashboards,
  automation, custom apps, behavior and mindfulness, privacy and security, training.
  4 columns, 2 under 960px, 1 under 520px.
- The new claims came from John in chat. They are recorded in EVIDENCE.md under
  "Confirmed by John in chat" with the exact wording allowed.
- Follow-up the same day: the grid label is now **Areas of experience** (John's word).
  App development added to interactive audio. Patent line corrected: one patent held, a
  second pending. Custom apps now "simple webpages, to small tools, to larger design
  systems." Sound familiar quotes replaced with John's: "I wish I had more time." /
  "We have all this data. How do we actually see it?" / "What the heck is AI, and what
  is it not?"
- John was unsure about **Explain**. Recommendation given: keep it, since it serves the
  "I don't know where AI helps" visitor. Unresolved; his call.

---

## 2026-10-21 (latest): Your path becomes a tree that lights up

**State: still on `pathway`, preview redeployed, not merged.**

John wanted the path to read as a process flow: a full-width tab bar with boxes under it
that are all gray on General and turn orange when a persona is picked. Built that way.

- Tabs now span the full width, four equal segments (2x2 on phones).
- The flow is a tree: a black rail on the left joins three lanes. "Everyone starts here"
  (Free Consultation, Explain), then Technology (5 boxes) and People & Culture (4 boxes),
  with arrows between boxes. On phones each lane stacks and the arrows point down.
- General: every box is stone gray. A persona tab adds `.picked` to `#flow`: that
  persona's boxes get `.on` (orange fill, black text, lift and shadow) and the rest
  fade to a dashed outline. Box copy still changes per persona from `PATH_COPY`.
- Free Consultation is in every persona's list, so it lights on every persona tab.
- Reduced motion turns off the lift and the transition.
- Markup ships the General state, so the section is complete with JS off.

---

## 2026-10-21 (later): polish pass on the pathway redesign

**State: still on `pathway`, preview redeployed, not merged. Production is unchanged.**

John asked for the redesign to be finished and made "really professional and clean." No
new claims about John were added. Every change is layout, trimming, or rewording of copy
already on the page.

### What changed

- **Your path is about 900px shorter on desktop.** Each track is now one card holding a
  timeline (dot per step, thin connecting line, "Learn more" on the right) instead of five
  boxed cards with arrows. Dimmed steps get a hollow dot and a grey title. Intro line is
  now "Every step is shown here. Pick a tab to see a typical path."
- **Who we help:** one button per card ("See your path"). The three extra "Schedule"
  buttons are gone; that action is already in the header, hero, close band, and contact.
- **Hero:** shorter lede, the Local/Experienced/Personable row removed (the values strip
  sits right below it), secondary button now "See How It Works" to `#path`. Fixed a grid
  bug that cut the "Sound familiar?" rule about 100px short; the C mark was resized to
  match.
- **About:** paragraphs tightened. "Selected work" is now a five-item list with bold
  labels. The 100% / INW / Free stats and the three pillars were removed as filler.
- **Contact:** "Book a Free Discovery Call" renamed to "Book your free consultation" to
  match the rest of the site. Phone and service area fill the empty left column. The
  button under the calendar is now a secondary "Open the booking page" fallback. Email is
  still left off because inlandcustomtech.com is not registered.
- **Service pages:** real breadcrumb (Home / Your path / Step). The "Example coming soon"
  sections on Free Consultation and Implement were removed. "literally" cut on Evaluate.

### Checked

No overflow at 390 or 1440, no console errors, tabs still dim six steps on Enterprise,
every `services/` link resolves, no em dashes.

The four open questions in the entry below are unchanged and still waiting on John.

---

## 2026-10-21: evidence audit and the "Your path" redesign

**State: on a branch, deployed to preview, not merged. Production is unchanged.**

### Where things are

| | |
|---|---|
| Branch | `pathway`, pushed |
| Preview | <https://pathway.inland-custom-tech.pages.dev> |
| Production | <https://inland-custom-tech.pages.dev>, still the old page on `main` |
| Screenshots | `~/Desktop/inland-pathway-review/`, eight PNGs, desktop and mobile on each tab |

The Pages project is direct upload, not git connected. Pushing a branch deploys nothing.
The preview exists because it was deployed on purpose:

```sh
wrangler pages deploy site --project-name=inland-custom-tech --branch=pathway
```

Any branch that is not `main` lands as a preview. Only `main` is production.

### What changed

**Part 1, the evidence audit.** All 93 repos in the `gu-27` org were read, plus the local
checkouts in `~/projects` and `cv/cv.json`. The result is [EVIDENCE.md](EVIDENCE.md): one
entry per project with what it is, what John did, which pathway steps it proves, which
persona it fits, the source, and a PUBLIC-OK or ASK-JOHN flag. CLAUDE.md rule 6 now
requires checking it before any claim about John goes on the site.

**Part 2, the home page.** The services matrix and the "How it works" tabs are gone. One
`#path` section replaces both: Free Consultation, Explain, then two parallel tracks for
Technology and People & Culture. A persona toggle rewrites each card's line and fades the
steps that persona does not usually need. Nothing is hidden and Free Consultation stays
highlighted on every tab. Nine service pages were added under `site/services/`, one per
step, each ending in the same booking action.

Pricing is gone, including the nav link and the `$0` stat in About.

### Three structural changes to know about

1. **Booking URLs moved to `site/js/site.js`.** Ten pages need them now, so "one place"
   could no longer mean "inside index.html". CLAUDE.md rule 3 was updated to match.
2. **Service pages share `site/services/service.css`.** Still no build step. Inlining the
   same 6KB nine times was the worse option.
3. **The three "Who we help" buttons pointed at the deleted `#matrix`.** They now go to
   `#path` and preselect that persona's tab. Their text changed from "Learn More" to
   "See your path".

### What was checked

- No horizontal overflow at 390 or 1440, measured with `documentElement.scrollWidth`.
- Tabs work with arrow keys, Home and End, with a roving tabindex and `aria-selected`.
  The panel's `aria-labelledby` follows the selected tab.
- With JavaScript off the section renders complete on General.
- All nine service pages return 200 and all three booking buttons on each resolve to the
  calendar URL.
- No dead anchors, no console errors.
- Dimmed cards de-emphasize the border and the number, not the text color, so contrast
  still passes.

One known quirk: `.html` links 308-redirect to extensionless URLs on Cloudflare Pages.
Harmless, and it keeps the files openable straight from disk. Change the links only if
the redirect hop starts to bother you.

### Open, and waiting on John

Four answers block specific claims. The detail is in EVIDENCE.md under "TODOs for John".

1. **The startup.** `cv.json` says CEO, Moea Technologies, Inc., 2020-present, and
   nothing more. There is **no computer vision and no mobile app anywhere in the org**.
   The only spatial audio is `gu-27/ams`, which never mentions Moea. The startup line was
   deliberately left out of every "Why John" block rather than published unverified.
   **To add it:** each page in `site/services/` carries a `PENDING JOHN` comment marking
   the exact spot. Nine files, one paragraph each.
2. **Dependable HVAC.** Named as a client site. It is not in the org and not on this
   machine. Where does it live, and may it be named?
3. **May pro teams be named?** 43 engagements with 35 organizations are in `gscg-brain`,
   some NDA-flagged. All off the site until a list is approved.
4. **May the client sites be named?** `first-call-tax`, `inland-nw-tax`, `lawngest-yard`.

### To finish this

```sh
git checkout pathway
# make any changes John asks for
wrangler pages deploy site --project-name=inland-custom-tech --branch=pathway  # re-preview
# only when John says so:
git checkout main && git merge pathway && git push
wrangler pages deploy site --project-name=inland-custom-tech                   # production
```

Do not merge or deploy to production without John saying so.

### Still true from before this session

`inlandcustomtech.com` is still not registered. The Phase 2 migration in
[MIGRATION-PLAN.md](MIGRATION-PLAN.md) is still planned and still not approved. Nothing
in this session touched `gu-27/inland-nw-ai` or inlandnw.ai.

## 2026-11-12 (evening): queue from the voice session

On `range-spectrum`, sandbox only:

- Hero is Option D: headline left, three lanes (Automation, Analytics, AI) right. "+18%" sample removed.
- Your path copy now scales by persona (personal, business, team, organization automation and training).
- New page 06 "Built with": Claude block, "Experience with Copilot and ChatGPT. Deep implementation with Claude.",
  one-color tool row, three kits (Knowledge Kit, Startup Kit, Automation Starter), three sample builds drawn as
  house-style diagrams (follow-up assistant, anonymizer, program dashboard; all PUBLIC-OK in EVIDENCE.md).
- Tool marks: simple-icons 16.37 paths in soft gray for GitHub, Cloudflare, n8n, GitHub Copilot; Claude in orange.
  Names in type for ChatGPT, Gemini, Microsoft 365, Google Workspace, Zapier (brand rules or no clean mono mark).
- BRAND.md and CLAUDE.md updated for the document pages, hero lanes, diagrams, and tool-mark rules.

Waiting on John: approve the kits wording; name his dashboard tool for the row; OK the Claude line on the live site.

## 2026-11-12 (night): live on inlandcustomtech.com

- John bought inlandcustomtech.com in Cloudflare. Attached apex and www to the Pages project from the dashboard.
- PR #1 (INTENT.md) and PR #2 (the sandbox work plus the triage UI pass) merged to main.
- Deployed main to production by dashboard upload (zip of `site/`). inlandcustomtech.com serves the new site.
- Still to do: www → apex redirect rule; Email Routing for john@inlandcustomtech.com (destination inbox to confirm with John); Gmail "Send mail as".

## 2026-11-12 (late): deploys go through GitHub

- New Cloudflare Pages project `inlandcustomtech`, connected to `gu-27/inland-custom-tech`. Production branch `main`, output `site`, no build.
- inlandcustomtech.com and www moved from the old direct-upload project to it. A short outage while certificates reissued, approved by John.
- www → apex Redirect Rule on the zone (301, query string kept).
- Old project `inland-custom-tech` left as a frozen backup at inland-custom-tech.pages.dev. Delete after a clean week.
- Domains Active with SSL on the new project.
- Email Routing on: john@inlandcustomtech.com forwards to John's Gmail; MX, SPF and DKIM records added. Catch-all left disabled.
- Still to do: Gmail "Send mail as" (John, needs a Google app password); delete the old Pages project after a clean week.

## 2026-11-15: Where it helps is live

- PR #3 merged: page 05 / 08 "Where it helps", six departments (Marketing, Sales & Clients, Finance & Accounting, Operations, People & HR, Strategy & Leadership), four ways each. Finance notes that the accountant keeps the books.
- Waiting on John: cut or reword any card that does not sound like him.
