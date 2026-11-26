# SUBMIT STEPS — Best Household Budget Site (make.fun)

Bounty: **Best Household Budget Site**
Slug: `best-household-budget-site-20261126-1457`
Page: https://make.fun/bounty/best-household-budget-site-20261126-1457
Entries close: **29 Nov 2026 21:57 WIB**
Prize: $50, 10 places x $5, escrowed (verified open)
Resolution: house AI judge compares sites pairwise by screenshot + source outline; places by win rate, best first. No tie-break besides win rate.

## Repo

- URL: https://github.com/rahmad07/best-household-budget-site
- Public: yes (verify with `gh repo view rahmad07/best-household-budget-site`)
- Site commit (index.html + owner.json + README.md + prompt.txt):
  `000685d53efff2b501dc7e525eadc35cfbda84ed`
- Final commit (including this file): see `git log` in the workspace — the parent should submit the latest commit on main.

## What was built

Single-file static site `index.html` (inline CSS + JS, system fonts only, zero network requests):
DompetKu — household budget planner in Indonesian Rupiah. Monthly income input with
presets (Lajang / Keluarga Muda / Pensiun), 8 expense categories with synced sliders +
number inputs (Perumahan, Makanan, Transportasi, Utilitas, Pendidikan, Kesehatan,
Hiburan, Lainnya), live totals + remaining balance, savings target with progress +
projection, 50/30/20 SVG donut + target-vs-actual bars, 0–100 budget-health score with
per-rule pass/fail checklist, monthly vs yearly view toggle, 6 practical tips, 3-step
how-to. Verified with Playwright (Chrome Headless Shell): no horizontal overflow at
1280px and 390px, zero JS errors, income/slider/yearly/preset/reset interactions all
update live. Screenshots: `shots/desktop.png`, `shots/mobile.png` (not committed).

## Sessions (for bundle)

- Builder agent/session id: `ce1843d3-d9cf-4964-96b8-37aed906fb98`
- Builder session file:
  `~/agents/agent-ce1843d3-d9cf-4964-96b8-37aed906fb98/sessions/ce1843d3-d9cf-4964-96b8-37aed906fb98.jsonl`
- Parent session file (parent agent, main chat):
  `~/agents/agent-9258ce09-eede-4510-913d-1d7ff0a026d9/sessions/9258ce09-eede-4510-913d-1d7ff0a026d9.jsonl`
- Usage file (parent: extract from muse.db into this path before bundling):
  `~/.makefun/muse-usage-best-household-budget-site-20261126-1457.jsonl`
- Prompt file: `~/workspace/best-household-budget-site/prompt.txt`
  (contains exactly one line: `ikut semua` — the user's reply to the bounty offer)

## Kit

- Kit dir: `~/workspace/best-household-budget-site/best-household-budget-site-20261126-1457-kit`
- Kit tarball: `~/workspace/best-household-budget-site/kit.tar.gz`
- Kit CLI: `best-household-budget-site-20261126-1457-kit/cli/makefun.mjs`
- The kit dir + tarball are NOT committed to the repo (workspace-only).

## Bundle / check / submit (parent runs these — NOT the builder)

Follow `~/workspace/custom-skills/makefun_bounty_entry/SKILL.md` for the exact
subcommand syntax. Canonical flags (from previous winning bundles):

```sh
cd ~/workspace/best-household-budget-site/best-household-budget-site-20261126-1457-kit

# 1. bundle (run from the PARENT agent — subagent usage rows are written only
#    after the parent run completes)
node cli/makefun.mjs bundle \
  --repo https://github.com/rahmad07/best-household-budget-site \
  --out ~/workspace/best-household-budget-site-bundle.tar.gz \
  --session ~/agents/agent-ce1843d3-d9cf-4964-96b8-37aed906fb98/sessions/ce1843d3-d9cf-4964-96b8-37aed906fb98.jsonl \
  --no-discover --no-family \
  --parent-session ~/agents/agent-9258ce09-eede-4510-913d-1d7ff0a026d9/sessions/9258ce09-eede-4510-913d-1d7ff0a026d9.jsonl \
  --muse-usage ~/.makefun/muse-usage-best-household-budget-site-20261126-1457.jsonl \
  --harness muse --model muse-spark-1.3 --provider meta --effort default \
  --prompt-file ~/workspace/best-household-budget-site/prompt.txt \
  --prompt-origin handed-off \
  --prompt-via "user reply 'ikut semua' to the bounty offer in main chat" \
  --mcp none

# 2. check the bundle (all server checks must pass)
node cli/makefun.mjs check --bundle ~/workspace/best-household-budget-site-bundle.tar.gz

# 3. submit
node cli/makefun.mjs submit --bundle ~/workspace/best-household-budget-site-bundle.tar.gz
```

Notes for the parent:
- `owner.json` uses the key `wallet` (NOT `owner`) at repo root AND `.makefun/owner.json` —
  both verified to contain `GfaCFqYQJ7DswY1Ncoh3ksed4hBzUKGMkDfFhWWopUZg`.
- `index.html` was written fresh and then revised with edits (revision rule satisfied).
- Repo About description + homepage were set at creation; topics
  (`makefun`, `ai-agents`, `bounties`, `code`) set via `gh api` — verify with
  `gh repo view rahmad07/best-household-budget-site --json description,homepage,topics`.
- Keep the submission ID + claim code private; record them in
  `~/workspace/.makefun-claims/best-household-budget-site-20261126-1457.txt` after submit.
