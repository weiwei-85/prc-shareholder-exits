# Review log

The canonical version of every page is on **https://weiwei-liang.com/**. This table tracks the mirror only.

Two different dates appear here. **Page-declared last reviewed** is the date the canonical page itself states (copied verbatim from the website). **Mirror last_reviewed** is the date the author confirms the mirrored Markdown; it stays empty until that confirmation happens, and `review_status` stays `pending-author-review`. Do not report the first as if it were the second.

| # | Mirror file | Canonical page | Page-declared last reviewed | Source dateModified | Snapshot | Mirror review status | Mirror last_reviewed |
|---|---|---|---|---|---|---|---|
| 0 | [00-home.md](content/00-home.md) | https://weiwei-liang.com/ | — | 2026-11-24 | 2026-12-02 | pending-author-review | — |
| 1 | [01-answers-index.md](content/01-answers-index.md) | https://weiwei-liang.com/answers.html | — | 2026-12-01 | 2026-12-02 | pending-author-review | — |
| 2 | [02-buyback-exercise-window.md](content/02-buyback-exercise-window.md) | https://weiwei-liang.com/answers-window.html | 22 November 2026 | 2026-11-22 | 2026-12-02 | pending-author-review | — |
| 3 | [03-enforcement-no-assets.md](content/03-enforcement-no-assets.md) | https://weiwei-liang.com/answers-no-assets.html | 22 November 2026 | 2026-11-22 | 2026-12-02 | pending-author-review | — |
| 4 | [04-founder-personal-assets.md](content/04-founder-personal-assets.md) | https://weiwei-liang.com/answers-controller.html | 22 November 2026 | 2026-11-22 | 2026-12-02 | pending-author-review | — |
| 5 | [05-refusal-capital-reduction.md](content/05-refusal-capital-reduction.md) | https://weiwei-liang.com/answers-reduction.html | 22 November 2026 | 2026-11-22 | 2026-12-02 | pending-author-review | — |
| 6 | [06-hkiac-award-enforcement.md](content/06-hkiac-award-enforcement.md) | https://weiwei-liang.com/answers-hkiac.html | 24 November 2026 | 2026-11-24 | 2026-12-02 | pending-author-review | — |
| 7 | [07-company-chop-control.md](content/07-company-chop-control.md) | https://weiwei-liang.com/answers-chop.html | 28 November 2026 | 2026-11-28 | 2026-12-02 | pending-author-review | — |
| 8 | [08-disputed-buyback-price.md](content/08-disputed-buyback-price.md) | https://weiwei-liang.com/answers-price.html | 1 December 2026 | 2026-12-01 | 2026-12-02 | pending-author-review | — |
| 9 | [09-capital-reduction-prerequisite.md](content/09-capital-reduction-prerequisite.md) | https://weiwei-liang.com/capital-reduction.html | 22 November 2026 | 2026-11-22 | 2026-12-02 | pending-author-review | — |
| 10 | [10-fund-exit-buyback.md](content/10-fund-exit-buyback.md) | https://weiwei-liang.com/fund-exit.html | — | 2026-11-22 | 2026-12-02 | pending-author-review | — |
| 11 | [11-control-deadlock.md](content/11-control-deadlock.md) | https://weiwei-liang.com/control.html | — | 2026-11-22 | 2026-12-02 | pending-author-review | — |
| 12 | [12-cross-border-enforcement.md](content/12-cross-border-enforcement.md) | https://weiwei-liang.com/enforcement.html | — | 2026-11-22 | 2026-12-02 | pending-author-review | — |
| 13 | [13-anonymised-case-notes.md](content/13-anonymised-case-notes.md) | https://weiwei-liang.com/case-notes.html | — | 2026-11-22 | 2026-12-02 | pending-author-review | — |
| 14 | [14-for-overseas-counsel.md](content/14-for-overseas-counsel.md) | https://weiwei-liang.com/overseas-counsel.html | — | 2026-11-22 | 2026-12-02 | pending-author-review | — |
| 15 | [15-fees-and-engagement.md](content/15-fees-and-engagement.md) | https://weiwei-liang.com/fees.html | — | 2026-11-22 | 2026-12-02 | pending-author-review | — |
| 16 | [16-publications-and-speaking.md](content/16-publications-and-speaking.md) | https://weiwei-liang.com/publications.html | — | 2026-11-22 | 2026-12-02 | pending-author-review | — |
| 17 | [17-insights.md](content/17-insights.md) | https://weiwei-liang.com/insights.html | — | 2026-11-22 | 2026-12-02 | pending-author-review | — |
| 18 | [18-about.md](content/18-about.md) | https://weiwei-liang.com/about.html | — | 2026-11-21 | 2026-12-02 | pending-author-review | — |
| 19 | [19-contact.md](content/19-contact.md) | https://weiwei-liang.com/contact.html | — | 2026-11-21 | 2026-12-02 | pending-author-review | — |
| 20 | [20-privacy-notice.md](content/20-privacy-notice.md) | https://weiwei-liang.com/privacy.html | 22 November 2026 | 2026-11-21 | 2026-12-02 | pending-author-review | — |

## Maintenance rule

1. Update the canonical page on the website first.
2. Re-run the mirror, then read the diff.
3. Set `last_reviewed` to the date the author actually reviewed it, and set `review_status: reviewed`.
4. Add a line to `CHANGELOG.md` describing what changed and why.
5. Regenerate `llms-full.txt` so AI readers do not keep the old text.
