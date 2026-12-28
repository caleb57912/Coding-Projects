# Coding Projects

Python projects grouped by theme, starting with security tools. The repo is at the planning stage: it holds READMEs and build plans, no code yet.

## Layout
| Path | What it is |
|---|---|
| `security-tools/ROADMAP.md` | Build order and which library each tool uses |
| `security-tools/<domain>/<tool>/` | One folder per tool. Domains: `recon`, `forensics`, `log-analysis`, `automation`, `threat-intel` |
| `_templates/project-README.md` | README every project starts from |

First up is `security-tools/recon/port-scanner`, built in milestones M1 to M5 listed in its README.

## Run
Each project has its own virtual environment and pinned `requirements.txt`. From the project folder, in Git Bash:

```bash
python -m venv .venv
source .venv/Scripts/activate
pip install -r requirements.txt
python main.py --help
```

No test setup exists yet.

## Conventions
- These are learning projects. Follow the milestones in order and don't build ahead of the current one unless asked.
- Project READMEs follow `_templates/project-README.md`. Add Usage, How it works and What I learned once the tool runs.
- When a project's status changes, update its README, the roadmap and the root index together.
- Read keys and secrets from environment variables. Replace private values in samples with `<REDACTED>`.
- Scan only systems you own or are authorized to test.
- `.py` and `.sh` use LF line endings, `.ps1` uses CRLF.
- No inline comments in code.
