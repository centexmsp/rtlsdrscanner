# 🎛️ RTL-SDR Scanner 📡

Phase 24 on the M5, 2026-12-31 9:09 AM CT. consolidation phase 24: merged #5; removed none; worktrees left: none. Main is `3cf019cb`. Pull #5 recorded pulls #3 and #4. This follow-up pull records that merge. The earlier 8:50 AM CT paragraph that called the STEP DOCS pull current is retained history. The parent update was not applied.

Phase 24 on the M5, 2026-12-31 8:50 AM CT. consolidation phase 24: merged #3 and #4; removed none; worktrees left: none. Main is `5f156837`. `PLAN.md` is on main. Pull #4 ignores `.cursor/hooks/logs/`. That path stays on disk. This STEP DOCS pull records those merges. The earlier Phase 24 paragraph that says this pull request adds `PLAN.md` is retained history from the PLAN.md pull. The parent update was not applied.

Phase 24 on the M5, 2026-12-31. This pull request adds `PLAN.md` and the README standard sections. Checkout is `~/rtlsdrscanner`. Main before this branch is `0ac03ce9`. Consolidation links: [STANDARDS_SSOT.md](https://github.com/centexmsp/repository-restructuring/blob/c69be6912e470a33978d25fee8060d2040537685/docs/STANDARDS_SSOT.md) (L1), [REPO_HOME_ONE_CHECKOUT_SSOT.md](https://github.com/centexmsp/repository-restructuring/blob/c69be6912e470a33978d25fee8060d2040537685/docs/REPO_HOME_ONE_CHECKOUT_SSOT.md) (L3), [cos-workqueue RULES.md](https://github.com/centexmsp/cos-workqueue/blob/b2ac6404798800fd9662c6a07e37a0f1f8e8f873/RULES.md) (L4), catalog row [CENTEXMSP_GITHUB_ACCOUNT_REPO_CATALOG_SSOT.md](https://github.com/centexmsp/repository-restructuring/blob/c69be6912e470a33978d25fee8060d2040537685/docs/CENTEXMSP_GITHUB_ACCOUNT_REPO_CATALOG_SSOT.md#3-full-roster) section 3, row `rtlsdrscanner`. Plan: [PLAN.md](PLAN.md). The Phase 17 and Phase 16 sentences that say `PLAN.md` is still absent are retained history. This checkout is a GitHub fork of `d4v0l4p/rtlsdrscanner`. The parent update was not applied.

Phase 17 on the M5, 2026-12-25 6:38 AM CT. Survivor moved from `~/developer/rtlsdrscanner` to `~/rtlsdrscanner`. Main is `3cc1485a`. This checkout is a GitHub fork of `d4v0l4p/rtlsdrscanner`. The parent update was not applied. `PLAN.md`, `CHANGELOG.md`, `wiki/HANDOFF.md`, and `wiki/ROADMAP.md` are still absent.

Phase 16 on the M5, 2026-12-21 6:26 PM CT. Survivor is `~/developer/rtlsdrscanner` on main `2f1cc0c`. This checkout is a GitHub fork of `d4v0l4p/rtlsdrscanner`. The only fork commit adds Dependabot hygiene. Parent main is 3 commits ahead, including a requirements package-name fix. That parent update was not applied in this phase. No lane was removed. `PLAN.md`, `CHANGELOG.md`, `wiki/HANDOFF.md`, and `wiki/ROADMAP.md` are still absent.

A powerful and user-friendly software tool for scanning radio frequencies using RTL-SDR devices. This scanner covers a wide frequency range with customizable settings, real-time signal analysis, and an intuitive interface.

## 🚀 Features
- 📶 **Wide Frequency Coverage**: Scan from 24 MHz to 1766 MHz.
- ⚙️ **Customizable Settings**: Set start/stop frequencies and step sizes with optional default values.
- 📊 **Real-Time Visualization**: Analyze and display signal strengths using a dynamic power spectrum plot.
- ⏱️ **Efficient Scanning**: Utilizes a progress bar for better tracking.
- 🖥️ **Interactive Menu**: Welcomes users with a stylish interface including author credit and GitHub link.

## 🛠️ Installation

### Prerequisites
Ensure you have Python 3 installed along with the following libraries:
- `numpy`
- `matplotlib`
- `rtlsdr`
- `tqdm`

### Installation Steps

1. **Clone the repository:**
   ```bash
   git clone https://github.com/timdigga/rtlsdrscanner
   cd rtlsdrscanner
   ```

2. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

3. **Run the scanner:**
   ```bash
   python rtl_sdr_freq_scanner.py
   ```

4. **Follow the on-screen prompts** to start scanning.

## 🔍 Usage

The program will prompt you to enter the start and stop frequencies, as well as the step size. Press **Enter** to use the default values.

## 📡 Example

```
################################################
#                                              #
#              RTL SDR SCANNER                #
#                                              #
#                by Tim Digga                 #
#    GitHub: https://github.com/timdigga       #
#                                              #
################################################

Enter start frequency in MHz (default 24):
Enter stop frequency in MHz (default 1766):
Enter step size in kHz (default 200):

Scanning from 24.0 MHz to 1766.0 MHz...
Scanning frequencies: 100%|████████████████████| 1000/1000 [00:30<00:00, 33.33 freq/s]
High-power frequencies detected at (MHz): [88.5, 101.7, 145.0]
```

## 🤝 Contributing

Feel free to submit issues or fork the repository to contribute improvements.

## 🤓 About the Author
Developed with passion by **Tim Digga**.  
GitHub: [timdigga](https://github.com/timdigga)

## 📜 License
MIT License.

## Status
Lifecycle active. Plan, work orders, and pending work: [PLAN.md](PLAN.md).

## Quickstart
Documented run `python3 rtl_sdr_freq_scanner.py` failed on 2026-12-31 with `ModuleNotFoundError: No module named 'numpy'`. `requirements.txt` lists `matplotlib.pyplot` and `rtlsdr`. `pip index versions` found no matching distribution for those two names. Parent `requirements.txt` lists `matplotlib` and `pyrtlsdr`. This docs pull does not edit `requirements.txt`.

```bash
git clone git@github.com:centexmsp/rtlsdrscanner.git ~/rtlsdrscanner
cd ~/rtlsdrscanner
pip install -r requirements.txt
python rtl_sdr_freq_scanner.py
```

## Layout
| Path | What lives there |
|---|---|
| rtl_sdr_freq_scanner.py | scanner script |
| requirements.txt | Python package names |
| LICENSE | MIT License |
| PLAN.md | plan, work orders, pending work |

## Configuration
No secret value is declared in this repository. Secrets: 1Password CLI per [RUL-S10](https://github.com/centexmsp/cos-workqueue/blob/b2ac6404798800fd9662c6a07e37a0f1f8e8f873/RULES.md#rul-s10) and [RUL-C100](https://github.com/centexmsp/cos-workqueue/blob/b2ac6404798800fd9662c6a07e37a0f1f8e8f873/RULES.md#rul-c100).

## Testing
No test command is declared in this repository. `python3 -m py_compile rtl_sdr_freq_scanner.py` succeeded on 2026-12-31. Coverage target: [STANDARDS_SSOT.md](https://github.com/centexmsp/repository-restructuring/blob/c69be6912e470a33978d25fee8060d2040537685/docs/STANDARDS_SSOT.md#4-testing-standards) section 4. Hosted Actions stay frozen; local merge evidence applies.

## Security
This repository has no `SECURITY.md`. Secret handling follows [RUL-S10](https://github.com/centexmsp/cos-workqueue/blob/b2ac6404798800fd9662c6a07e37a0f1f8e8f873/RULES.md#rul-s10) and [RUL-C100](https://github.com/centexmsp/cos-workqueue/blob/b2ac6404798800fd9662c6a07e37a0f1f8e8f873/RULES.md#rul-c100). RF use stays RX-only.

## Contributing
One survivor checkout at `~/rtlsdrscanner`; no worktrees; one task at a time. Branch from `main`, open a small pull request, and wait for review.

## Standards and rules
- Program SSOT: [STANDARDS_SSOT.md](https://github.com/centexmsp/repository-restructuring/blob/c69be6912e470a33978d25fee8060d2040537685/docs/STANDARDS_SSOT.md), [CONSUMER_SSOT_BACKLINK_MINIMUM.md](https://github.com/centexmsp/repository-restructuring/blob/c69be6912e470a33978d25fee8060d2040537685/docs/CONSUMER_SSOT_BACKLINK_MINIMUM.md)
- One checkout: [REPO_HOME_ONE_CHECKOUT_SSOT.md](https://github.com/centexmsp/repository-restructuring/blob/c69be6912e470a33978d25fee8060d2040537685/docs/REPO_HOME_ONE_CHECKOUT_SSOT.md)
- Plan and README format: [PROJECT_PLAN_FILE_SSOT.md](https://github.com/centexmsp/repository-restructuring/blob/c69be6912e470a33978d25fee8060d2040537685/docs/PROJECT_PLAN_FILE_SSOT.md), [README_STANDARD_SSOT.md](https://github.com/centexmsp/repository-restructuring/blob/c69be6912e470a33978d25fee8060d2040537685/docs/README_STANDARD_SSOT.md)
- RF lab: [RF_SDR_AND_MULTIMODAL_SENSOR_LAB_SSOT.md](https://github.com/centexmsp/repository-restructuring/blob/c69be6912e470a33978d25fee8060d2040537685/docs/RF_SDR_AND_MULTIMODAL_SENSOR_LAB_SSOT.md) section 8
- Rules that bind this repo: [cos-workqueue RULES.md](https://github.com/centexmsp/cos-workqueue/blob/b2ac6404798800fd9662c6a07e37a0f1f8e8f873/RULES.md): [RUL-S04](https://github.com/centexmsp/cos-workqueue/blob/b2ac6404798800fd9662c6a07e37a0f1f8e8f873/RULES.md#rul-s04), [RUL-S10](https://github.com/centexmsp/cos-workqueue/blob/b2ac6404798800fd9662c6a07e37a0f1f8e8f873/RULES.md#rul-s10), [RUL-C100](https://github.com/centexmsp/cos-workqueue/blob/b2ac6404798800fd9662c6a07e37a0f1f8e8f873/RULES.md#rul-c100), [RUL-C89](https://github.com/centexmsp/cos-workqueue/blob/b2ac6404798800fd9662c6a07e37a0f1f8e8f873/RULES.md#rul-c89)
- Hub catalog row: [CENTEXMSP_GITHUB_ACCOUNT_REPO_CATALOG_SSOT.md](https://github.com/centexmsp/repository-restructuring/blob/c69be6912e470a33978d25fee8060d2040537685/docs/CENTEXMSP_GITHUB_ACCOUNT_REPO_CATALOG_SSOT.md#3-full-roster) section 3, row `rtlsdrscanner`

## Related repositories
`repository-restructuring` is the standards hub. GitHub parent is [d4v0l4p/rtlsdrscanner](https://github.com/d4v0l4p/rtlsdrscanner).

## License
MIT. See [LICENSE](LICENSE). GitHub license is MIT License.

## Maintainers
in81 (owner).

## Docs-lint checklist
- [ ] Purpose line, status, and quickstart (documented scanner run failed on 2026-12-31 because numpy is absent; `requirements.txt` still lists `matplotlib.pyplot` and `rtlsdr`)
- [x] Layout table, config names only, testing, security, contributing
- [x] Standards and rules block with links
- [x] PLAN.md exists and is linked
- [ ] Related repos link back
- [ ] No box paths, no owner ids, no secrets
