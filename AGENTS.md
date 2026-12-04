# ABCalculator agent instructions

## Architecture and boundaries

- Flask routes and validation: `app.py`; Jinja UI: `templates/index.html`; browser behavior/styles: `static/`.
- `POST /calculate` accepts `{test_type, params}` and returns `{success, result}` or `{success, error}`. Statistical methods belong to `ab_test_analyzer`; preserve server validation, JSON contracts, and Russian UI copy.
- Supported modes: two-proportion Z, Welch T, chi-square, SRM, MDE. Never log experiment inputs/results or add telemetry without an explicit task; see `docs/PRIVACY.md`.
- Production: https://abcalculator.onrender.com. `render.yaml` uses Python 3.12.8, Gunicorn, and `/healthz`; merging to the deployment branch can deploy automatically. Preserve hosting unless requested.

## Setup and run

Run from the repository root. Prefer Python 3.12 to match CI/Render. Windows PowerShell:

```powershell
python -m venv venv
.\venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt -r requirements-dev.txt
python app.py
```

Open http://127.0.0.1:5000/; `/healthz` must return `{"status":"ok"}`. Stop with Ctrl+C.
On Linux/macOS activate with `source venv/bin/activate`. If PowerShell activation is blocked, invoke `.\venv\Scripts\python.exe` instead of `python` in the commands below; no policy change is needed.

## Checks

With the environment active, run the fast checks before and after a change:

```powershell
python -m compileall -q app.py tests
python -m pytest tests/test_flask_smoke.py tests/test_privacy.py -q
git diff --check
```

The fast suite covers `/`, `/healthz`, all five calculation modes, and privacy logging. For UI changes, install Chromium and run the existing browser/accessibility suite; its fixtures start local Flask on a free port:

```powershell
python -m playwright install chromium
python -m pytest tests/e2e -q
# Full Python suite, including browser tests:
python -m pytest -q
```

Browser tests require external Bootstrap/Chart.js CDNs. Keep `PLAYWRIGHT_BASE_URL` unset for local checks; setting it targets that deployment instead.
For frontend quality, CI uses Node.js 22 and `npm install --global @lhci/cli@0.15.1`, then `lhci autorun --config=lighthouserc.json` (starts Flask on port 5000; stop any existing server first). Thresholds: performance 0.75, accessibility 0.95, best practices/SEO 0.90. Production audits use the separate workflow/config and allow for Render cold starts.

## Task workflow and completion

- Use the existing [Pet Projects board](https://github.com/users/FominP/projects/2); do not create a new board or a parallel task file. Set Status, Size, Area, Priority, and the current Iteration on the issue.
- One issue, dedicated branch, focused PR against `main`; see `CONTRIBUTING.md`. Inspect `git status` first and preserve unrelated local changes, using a worktree when needed.
- Meet acceptance criteria, review the diff, and report exact commands/results and blocked checks. Add screenshots for UI changes. Do not claim unrun checks passed.
- Link the issue and include risk, deployment impact, and rollback in the PR. Move the issue to In review when ready; merge only after review.
- Keep secrets, virtual environments, caches, and generated reports out of commits. Avoid unrelated statistical changes, dependency upgrades, and refactors.
