# PLAN: rtlsdrscanner

| Field | Value |
|---|---|
| Repo | centexmsp/rtlsdrscanner |
| Checkout | ~/rtlsdrscanner (survivor checkout; no worktrees, no lane folders) |
| Default branch | main |
| Owner | in81 |
| Lifecycle | active |
| Last reviewed | 2026-12-31 |
| Hub catalog row | [CENTEXMSP_GITHUB_ACCOUNT_REPO_CATALOG_SSOT.md](https://github.com/centexmsp/repository-restructuring/blob/c69be6912e470a33978d25fee8060d2040537685/docs/CENTEXMSP_GITHUB_ACCOUNT_REPO_CATALOG_SSOT.md#3-full-roster) section 3, row `rtlsdrscanner` |
| Consolidation plan | ~/REPO-CONSOLIDATION-PLAN-2026-12-01-r3.md |
| Consolidation status | ~/backups/r3/STATUS-r3.md |

## 1. Purpose
A powerful and user-friendly software tool for scanning radio frequencies using RTL-SDR devices. This scanner covers a wide frequency range with customizable settings, real-time signal analysis, and an intuitive interface. See [README.md](README.md).

## 2. Standards and rules that apply
- Hub SSOT: [STANDARDS_SSOT.md](https://github.com/centexmsp/repository-restructuring/blob/c69be6912e470a33978d25fee8060d2040537685/docs/STANDARDS_SSOT.md) (L1), [CONSUMER_SSOT_BACKLINK_MINIMUM.md](https://github.com/centexmsp/repository-restructuring/blob/c69be6912e470a33978d25fee8060d2040537685/docs/CONSUMER_SSOT_BACKLINK_MINIMUM.md) (L2)
- One checkout: [REPO_HOME_ONE_CHECKOUT_SSOT.md](https://github.com/centexmsp/repository-restructuring/blob/c69be6912e470a33978d25fee8060d2040537685/docs/REPO_HOME_ONE_CHECKOUT_SSOT.md) (L3)
- Plan and README format: [PROJECT_PLAN_FILE_SSOT.md](https://github.com/centexmsp/repository-restructuring/blob/c69be6912e470a33978d25fee8060d2040537685/docs/PROJECT_PLAN_FILE_SSOT.md), [README_STANDARD_SSOT.md](https://github.com/centexmsp/repository-restructuring/blob/c69be6912e470a33978d25fee8060d2040537685/docs/README_STANDARD_SSOT.md)
- Repo-type standards: [RF_SDR_AND_MULTIMODAL_SENSOR_LAB_SSOT.md](https://github.com/centexmsp/repository-restructuring/blob/c69be6912e470a33978d25fee8060d2040537685/docs/RF_SDR_AND_MULTIMODAL_SENSOR_LAB_SSOT.md) section 8 (RX-only); [STANDARDS_SSOT.md](https://github.com/centexmsp/repository-restructuring/blob/c69be6912e470a33978d25fee8060d2040537685/docs/STANDARDS_SSOT.md#2-security-standards) (security); [LOCAL_PR_MERGE_EVIDENCE_SSOT.md](https://github.com/centexmsp/repository-restructuring/blob/c69be6912e470a33978d25fee8060d2040537685/docs/LOCAL_PR_MERGE_EVIDENCE_SSOT.md#1-freeze-holds-local-merge-freeze-hold-1) (1. Freeze holds (LOCAL-MERGE-FREEZE-HOLD-1))
- Rules: [cos-workqueue RULES.md](https://github.com/centexmsp/cos-workqueue/blob/b2ac6404798800fd9662c6a07e37a0f1f8e8f873/RULES.md) (L4): [RUL-S04](https://github.com/centexmsp/cos-workqueue/blob/b2ac6404798800fd9662c6a07e37a0f1f8e8f873/RULES.md#rul-s04) (owner yes for merges, deletes, deploys); [RUL-S10](https://github.com/centexmsp/cos-workqueue/blob/b2ac6404798800fd9662c6a07e37a0f1f8e8f873/RULES.md#rul-s10) and [RUL-C100](https://github.com/centexmsp/cos-workqueue/blob/b2ac6404798800fd9662c6a07e37a0f1f8e8f873/RULES.md#rul-c100) (secrets); [RUL-C89](https://github.com/centexmsp/cos-workqueue/blob/b2ac6404798800fd9662c6a07e37a0f1f8e8f873/RULES.md#rul-c89) (disk floors)
- Docs: [README.md](README.md), [AGENTS.md](AGENTS.md), [LICENSE](LICENSE). `CHANGELOG.md`, `SECURITY.md`, `CLAUDE.md`, `wiki/ROADMAP.md`, and `wiki/HANDOFF.md` are absent.

## 3. Current status
- 2026-12-31: this pull request adds PLAN.md and the README standard sections.
- Main head before this plan: `0ac03ce9`. After this pull request merges, `~/rtlsdrscanner` on main carries this file.
- Version / last release: version not declared; latest tag none recorded in this checkout.
- CI: `.github/workflows` is absent. `.github/dependabot.yml` still lists a weekly `github-actions` update. Hosted Actions for this consumer stay frozen. This docs phase does not thaw Dependabot.
- Open PRs: this PLAN.md and README pull request adds these files.
- 2026-12-31 GitHub read: no open pull request. Latest merged pull is #2 at `0ac03ce9`.
- 2026-12-31: the GitHub-read bullet was taken before this pull request was opened. This PLAN.md and README pull is the current docs update.
- Local-only work on the M5: 0 commits on `main` off the remote, 0 stashes. Local branch `r3/m5/docs-p17-rtlsdrscanner` is an ancestor of origin/main.
- This repo is a fork. GitHub `isFork` is true. GitHub parent is `d4v0l4p/rtlsdrscanner`. The local `upstream` remote URL is `https://github.com/timdigga/rtlsdrscanner.git`. `gh api repos/timdigga/rtlsdrscanner` returns `d4v0l4p/rtlsdrscanner`.
- `origin/main` is 5 commits ahead of `upstream/main` and 3 commits behind. Parent main is `288c2fc3`. The parent commits include a requirements package-name fix. This docs phase does not sync the parent update.
- Documented run `python3 rtl_sdr_freq_scanner.py` failed on 2026-12-31 with `ModuleNotFoundError: No module named 'numpy'`. Log: `~/backups/r3/p24-rtls-run.txt`.
- `python3 -m py_compile rtl_sdr_freq_scanner.py` succeeded on 2026-12-31 with exit 0. Log: `~/backups/r3/p24-rtls-compile.txt`.
- `requirements.txt` lists `numpy`, `matplotlib.pyplot`, `rtlsdr`, and `tqdm`. `pip index versions matplotlib.pyplot` and `pip index versions rtlsdr` both printed `No matching distribution found`. Parent `requirements.txt` lists `numpy`, `matplotlib`, `pyrtlsdr`, and `tqdm`. The scanner imports `matplotlib.pyplot` and `rtlsdr`. This docs phase does not edit `requirements.txt`.
- LICENSE is MIT. GitHub license is MIT License.
- RF use stays RX-only. This docs phase does not transmit.
- Hub checkout `~/repository-restructuring` has no `rtlsdrscanner` submodule path.
- 2026-12-31 8:43 AM CT: pull #3 merged at `a0c274ef`. PLAN.md and the README standard sections are on main. Checkout `~/rtlsdrscanner` equals GitHub main. rtlsdrscanner-W2 is done. consolidation phase 24: merged #3; removed none; worktrees left: none.
- 2026-12-31 8:43 AM CT: r3_prep printed STOP because untracked `.cursor/hooks/logs/policy-events.jsonl` dirtied the tree.
- 2026-12-31 8:50 AM CT: pull #4 merged at `5f156837`. `.cursor/hooks/.gitignore` ignores `logs/`. The hook log stays on disk. Checkout `~/rtlsdrscanner` equals GitHub main.
- 2026-12-31 8:50 AM CT: this STEP DOCS pull request records pulls #3 and #4. The earlier line that calls the PLAN.md and README pull current is retained history.
- 2026-12-31 8:50 AM CT: the GitHub-read bullet that named #2 as the latest merged pull is retained history. Latest merged pull is #4 at `5f156837`.
- 2026-12-31 8:50 AM CT: the Open PRs bullet that called the PLAN.md and README pull the current docs update is retained history. Pulls #3 and #4 merged. This STEP DOCS pull is the current docs update.
- 2026-12-31 8:50 AM CT: documented scanner run failure is recorded. rtlsdrscanner-W3 is done.
- 2026-12-31 8:50 AM CT: the earlier fork-divergence line that named 5 commits ahead and 3 commits behind is retained history from before pulls #3 and #4. Live recount: `origin/main` `5f156837` is 10 commits ahead of `upstream/main` and 3 commits behind. Parent main is still `288c2fc3`. This docs phase does not sync the parent update.
- 2026-12-31 9:09 AM CT: pull #5 merged at `3cf019cb`. STEP DOCS recorded pulls #3 and #4. Checkout `~/rtlsdrscanner` equals GitHub main. consolidation phase 24: merged #5; removed none; worktrees left: none.
- 2026-12-31 9:09 AM CT: the earlier STEP DOCS line that called pull #5 the current docs update is retained history. Latest merged pull is #5 at `3cf019cb`. This follow-up pull records that merge.
- 2026-12-31 9:09 AM CT: the earlier fork-divergence line that named 10 commits ahead at `5f156837` is retained history. Live recount: `origin/main` `3cf019cb` is 13 commits ahead of `upstream/main` and 3 commits behind. Parent main is still `288c2fc3`. This docs phase does not sync the parent update.
- 2026-12-31 9:09 AM CT: the earlier GitHub-read line that named #4 as the latest merged pull is retained history. Latest merged pull is #5 at `3cf019cb`.

## 4. Work orders (current)
ID format rtlsdrscanner-Wn. Priority P1-P5 ([STANDARDS_SSOT.md](https://github.com/centexmsp/repository-restructuring/blob/c69be6912e470a33978d25fee8060d2040537685/docs/STANDARDS_SSOT.md#13-work-ordering-standard-mandatory--2026-10-21) section 13). At most one is in progress.

| ID | Priority | Title | State (queued / in progress / review / done) | Acceptance (testable) | Branch / PR | Blocked on |
|---|---|---|---|---|---|---|
| rtlsdrscanner-W2 | P2 | Add PLAN.md (this file) and bring README to the 2026 template | review | PLAN.md and the README standard sections are on main | r3/m5/docs-p24-rtlsdrscanner-plan | none |
| rtlsdrscanner-W1 | P1 | Keep survivor checkout ~/rtlsdrscanner, current on main | queued | git status clean on main, 0 stashes, 0 commits off remote, no other checkout of this repo on disk | none | rtlsdrscanner-W2 |
| rtlsdrscanner-W3 | P3 | Record a passing documented scanner run, or keep the missing-numpy failure | queued | documented `python3 rtl_sdr_freq_scanner.py` result is recorded | none | rtlsdrscanner-W2 |

The first work-order table in this section is retained history from the PLAN.md pull. The current work order is the later table in this section.

Current work order after pulls #3 and #4:

| ID | Priority | Title | State (queued / in progress / review / done) | Acceptance (testable) | Branch / PR | Blocked on |
|---|---|---|---|---|---|---|
| rtlsdrscanner-W2 | P2 | Add PLAN.md (this file) and bring README to the 2026 template | done | PLAN.md and the README standard sections are on main `a0c274ef` | merged #3 | none |
| rtlsdrscanner-W1 | P1 | Keep survivor checkout ~/rtlsdrscanner, current on main | queued | git status clean on main, 0 stashes, 0 commits off remote, no other checkout of this repo on disk | none | none |
| rtlsdrscanner-W3 | P3 | Record a passing documented scanner run, or keep the missing-numpy failure | done | documented `python3 rtl_sdr_freq_scanner.py` result is recorded | none | none |

## 5. Pending work (queue, ordered)
| Pos | ID | Priority | Title | Why now / depends on |
|---|---|---|---|---|
| 1 | rtlsdrscanner-W2 | P2 | Add PLAN.md (this file) and bring README to the 2026 template | this pull request |
| 2 | rtlsdrscanner-W3 | P3 | Record a passing documented scanner run, or keep the missing-numpy failure | rtlsdrscanner-W2 |
| 3 | rtlsdrscanner-W1 | P1 | Keep survivor checkout ~/rtlsdrscanner, current on main | rtlsdrscanner-W2 |

The first pending-work table in this section is retained history from the PLAN.md pull. The current pending work is the later table in this section.

Current pending work after pulls #3 and #4:

| Pos | ID | Priority | Title | Why now / depends on |
|---|---|---|---|---|
| 1 | rtlsdrscanner-W1 | P1 | Keep survivor checkout ~/rtlsdrscanner, current on main | none |

## 6. Decisions and risks
- Parallel lanes are retired (one checkout, one task at a time).
- 2026-12-31: lifecycle is recorded as active because the GitHub repo is not archived and the survivor checkout is in use. Purpose is taken from the GitHub description. License is MIT from LICENSE and GitHub.
- no worktrees, no lane folders (phase 24)
- This docs phase does not sync the parent update.
- This docs phase does not thaw Dependabot.
- RF use stays RX-only.

## 7. Cross-references (keep two-way)
- Hub catalog: [CENTEXMSP_GITHUB_ACCOUNT_REPO_CATALOG_SSOT.md](https://github.com/centexmsp/repository-restructuring/blob/c69be6912e470a33978d25fee8060d2040537685/docs/CENTEXMSP_GITHUB_ACCOUNT_REPO_CATALOG_SSOT.md#3-full-roster) section 3, row `rtlsdrscanner`
- Wiki: `wiki/ROADMAP.md` and `wiki/HANDOFF.md` are absent.
- Related repos: `repository-restructuring` is the standards hub. GitHub parent is `d4v0l4p/rtlsdrscanner`.
- Rules: [cos-workqueue RULES.md](https://github.com/centexmsp/cos-workqueue/blob/b2ac6404798800fd9662c6a07e37a0f1f8e8f873/RULES.md)
- Renames: none recorded. The checkout moved from `~/developer/rtlsdrscanner` to `~/rtlsdrscanner` in Phase 17.

## 8. Change log of this plan
- 2026-12-31: created from live repository facts in branch `r3/m5/docs-p24-rtlsdrscanner-plan`.
- 2026-12-31 8:50 AM CT: STEP DOCS records pulls #3 and #4.
- 2026-12-31 9:09 AM CT: follow-up records pull #5.

Consolidation links: [STANDARDS_SSOT.md](https://github.com/centexmsp/repository-restructuring/blob/c69be6912e470a33978d25fee8060d2040537685/docs/STANDARDS_SSOT.md) (L1), [REPO_HOME_ONE_CHECKOUT_SSOT.md](https://github.com/centexmsp/repository-restructuring/blob/c69be6912e470a33978d25fee8060d2040537685/docs/REPO_HOME_ONE_CHECKOUT_SSOT.md) (L3), [cos-workqueue RULES.md](https://github.com/centexmsp/cos-workqueue/blob/b2ac6404798800fd9662c6a07e37a0f1f8e8f873/RULES.md) (L4), catalog row [CENTEXMSP_GITHUB_ACCOUNT_REPO_CATALOG_SSOT.md](https://github.com/centexmsp/repository-restructuring/blob/c69be6912e470a33978d25fee8060d2040537685/docs/CENTEXMSP_GITHUB_ACCOUNT_REPO_CATALOG_SSOT.md#3-full-roster) section 3, row `rtlsdrscanner`.
