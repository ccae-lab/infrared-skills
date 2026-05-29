# infrared.city SDK subproject

Python work for the infrared.city SDK Buildathon (urban climate analysis —
wind, solar, UTCI), packaged as a self-contained subproject inside the ENGAGE
repo. It does not interact with the React/Vite app.

## Requirements

- Python 3.10+ (developed on 3.13)
- An infrared.city API key

## Setup

### macOS / Linux

```bash
cd infrared
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env          # then edit .env and add your real key
python verify_setup.py
```

### Windows 11 (PowerShell)

```powershell
cd infrared
py -m venv .venv
.\.venv\Scripts\Activate.ps1   # if blocked: Set-ExecutionPolicy -Scope CurrentUser RemoteSigned
pip install -r requirements.txt
copy .env.example .env         # then edit .env and add your real key
python verify_setup.py
```

## API key

The SDK reads `INFRARED_API_KEY` from the environment. On import it also
auto-loads a local `.env` file (via `python-dotenv`), so the recommended
local-dev pattern is:

```
INFRARED_API_KEY=your-key-here   # in infrared/.env  (gitignored — never committed)
```

Then construct the client with no arguments:

```python
import infrared_sdk as ir
client = ir.InfraredClient()     # picks up INFRARED_API_KEY automatically
```

To set it as a persistent OS env var instead of using `.env`:

- macOS/Linux: `export INFRARED_API_KEY="your-key-here"` (add to `~/.zshrc`)
- Windows: `setx INFRARED_API_KEY "your-key-here"` (reopen the terminal after)

> **Security:** `.env` is gitignored. Never commit a real key. If a key is ever
> written into a tracked file, rotate it.

## Killer-app demo: Regenerative Microclimate Scorecard

`scorecard.py` runs the three focus analyses (UTCI + wind + solar) over a
Marseille site and compares a **baseline** (bare site) against a **regenerative
intervention** (real tree canopy fetched via the SDK and injected), scoring each
with the ported AT6012 metrics and rendering a one-page figure.

```bash
python scorecard.py                 # SAFE: preview tiling + validate, no billing
python scorecard.py --run           # LIVE: submit billable analyses, build scorecard
python scorecard.py --run --analyses utci --scenario baseline --max-tiles 1
```

> `--run` submits **billable** jobs. The default (no `--run`) only previews.

## SDK surface (v0.4.9)

- `InfraredClient` — orchestration: `run_area`, `run_area_and_wait`,
  `preview_area`, `check_area_state`, webhooks via `client.webhooks`
- Model requests: `WindModelRequest`, `SolarModelRequest`,
  `SolarRadiationModelRequest`, `UtciModelRequest`, `SvfModelRequest`,
  `PwcModelRequest`
- `preflight` — client-side diagnostics (no API call), e.g.
  `estimate_sun_context_loss(...)`

Docs: https://infrared.city/docs/sdk/ · Cookbook: https://github.com/Infrared-city/infrared-skills
