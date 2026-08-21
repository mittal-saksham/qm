# Portfolio review — nityamittal.github.io/portfolio

Source reviewed: `github.com/nityamittal/portfolio` @ main (index.html, 164,837 chars).
Reviewed 2026-08-21.

## Measured facts about the repo

| Thing | Value |
|---|---|
| `index.html` size | 164,837 chars, single file |
| `style="..."` attributes | 862 |
| `!important` declarations | 27 |
| `data-hover` attributes | 117 |
| `#nm-*` element ids | 33 |
| `<style>` blocks | 2 (3,919 chars total) |
| `<img>` tags / with `alt` | 52 / 52 |
| Featured projects | 6 |
| Projects with a link | 4 (PrivNLGBench and Wikispeech have none) |
| Live demos | 0 |
| Résumé PDFs shipped | 4 (Master CV, AI, SDE, "AI-Resume" duplicate) |
| Comments in repo | only in `README.md` and `js/hover.js`, both explaining why the design is like that |

## Positioning problems

- **Three identities, zero positions.** Hero reads "Business Analyst / AI Engineer /
  Software Engineer". The résumé section then says "Choose by role" and offers three PDFs.
  That is a dropdown, not a value proposition — it makes the reader do the segmentation.
  Pick the one lane you would defend in an interview.
- **Tricolon disease.** "ships, scales, and earns trust" / "low-latency, well-tested, and
  honest about what they do" / "smarter, faster, or more trustworthy" / "schema design,
  REST APIs, and JobQueue processing". One rhythm, four times: reads as LinkedIn cadence.
- **"RAG applications grounded in truth"** is a phrase, not a claim. Nobody advertises
  lie-based RAG.
- **The stat bar buries the lede.** Headline numbers are `4.0 GPA`, `~$70K saved`,
  `300+ students mentored` — a school metric, a rounding error at Amex scale, and a
  mentoring metric. The genuinely impressive item (Kabbage acquisition, ~20K
  small-business accounts migrated) is in bullet three where nobody scrolls.
- **Title/story mismatch.** "Associate – Digital Product Management" over bullets that are
  entirely data engineering. Readers take the title and move on; they do not resolve the
  discrepancy in your favor.
- **Honors go back to 2014.** Toastmasters youth evaluation contest, Green Olympiad Silver,
  Level 8 abacus — all from roughly age 14, on the page of someone finishing an MS.
  McKinsey Next Generation Women Leaders appears **twice as two separate cards** (2023 and
  2025). Selected twice is one good sentence, not two entries.
- **Phone number in plain text** with a `tel:` href on a public indexed page: scraper bait.

## Project problems

- Six featured, four linked, **zero running anywhere**. The site's own thesis is "I care
  about software that ships" and nothing on it has shipped to a URL.
- **PrivNLGBench** — the single most distinctive project (differential privacy benchmark,
  0.85 acc / 0.71 macro-F1, ECE 0.272 → 0.083) has **no link at all**.
- **Wikispeech** — the only open-source contribution, "4 PHP patches with 40+ PHPUnit
  tests", also unlinked. No Gerrit/Phabricator link.
- **The project set is the canonical 2025 CS-MS set**: from-scratch GPT, RAG assistant,
  MovieLens recommender, AI-text detector. Thousands of applicants have the same four.
  Nothing here is a thing only this candidate could have built.
- **Repo names read as coursework**, e.g.
  `MiniGPT-From-Scratch-Transformer-Language-Model-` — trailing hyphen and all.
- CineRank claims "<100ms personalized picks" with nothing to click; Needle claims
  "eliminating hallucinated citations" with no eval numbers, while PrivNLGBench (which does
  have numbers) is the one that is unlinked.

## The engineering contradiction

`README.md` brags: *"Plain static HTML, CSS, and vanilla JavaScript. No framework, no build
step, no runtime CDN dependencies."* What that actually means:

- 165KB single HTML file, all styling hand-inlined across **862 `style` attributes**
- **27 `!important`s**, load-bearing — mobile layout works by overriding your own inline styles
- `js/hover.js` exists to **reimplement `:hover`**: it reads a `data-hover` attribute and
  string-concatenates CSS onto the element's inline style, because inline styles cannot
  express pseudo-classes

So: a framework was not avoided, it was reinvented, and a JS polyfill was shipped for a CSS
feature from 1996. The site is the code sample, and right now it argues against the
candidate. This is a two-hour fix (real stylesheet, real class names, delete `hover.js`).

## Why it isn't producing interviews or OAs

The portfolio is not the binding constraint. The funnel is
`application → ATS/résumé screen → OA → recruiter call`, and a personal site is opened, at
best, *after* the OA is already passed. Optimizing it was work on the least causal step.
Where the funnel actually breaks, in order of likely impact:

1. **Summer 2025 is empty.** MS Aug 2024 – May 2026 with no internship between year one and
   year two. The education timeline on the page makes the gap legible without stating it.
   For new-grad screens this is the loudest signal on the site.
2. **Last industry work ended Jul 2024**, was in India, and was in a role titled product
   management. For a US "AI Engineer" req, there is no production ML in the work history —
   every ML artifact is coursework.
3. **Work authorization is never addressed.** For a May 2026 international grad this is the
   first field on many screens; silence gets read as the expensive answer. If OPT/STEM-OPT
   applies, that is 3 years of no-sponsorship-needed and it belongs in the résumé header,
   not omitted.
4. **4.0 at Michigan is table stakes** in this applicant pool and signals coursework
   completion, not shipping.
5. **Volume and targeting are probably the real problem.** Cold Easy-Apply at any volume
   converts near zero in this market; referrals convert one to two orders of magnitude
   better. The Amex alumni network plus U-M GradSWE plus the MHacks judging connection is a
   large untapped referral surface with no evidence of use.
6. **Four résumé PDFs means no control over which one was submitted where**, and no way to
   attribute what worked.

## Fix list, in priority order

1. One identity ("ML/backend engineer"), one primary résumé. Kill the "choose by role" rack.
2. Résumé header: work authorization status, graduation date, one line of positioning.
3. Fill the summer-2025 gap narratively — research assistantship, contract work, or a
   shipped side project with users — and give it a dated entry in Experience.
4. Lead the Amex entry with Kabbage (20K accounts, acquisition migration), not $70K.
   Reframe the title as "Associate, Digital Product Management (data engineering, AML)".
5. Deploy one project to a public URL. One live demo outranks six cards. Link PrivNLGBench
   and the Wikispeech patches or delete those cards.
6. Build one project nobody else in the pool has. PrivNLGBench is the closest thing to it —
   extend it rather than adding a seventh canonical project.
7. Truncate honors at university entry. Merge the two McKinsey cards into one
   ("selected 2023 and 2025").
8. Move CSS into `css/`, use real class names, delete `js/hover.js`.
9. Remove the plain-text phone number.
10. Shift effort from the site to referrals and targeted applications; track which résumé
    went where.
