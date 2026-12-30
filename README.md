<img src="docs/assets/social.png" alt="C4 AI. Fix a broken AI agent and prove the fix." width="100%">

# C4 AI

C4 AI repairs another AI agent and proves that the repair breaks nothing.

When a support agent makes a wrong decision, C4 reproduces the failure, asks Grok for a corrected prompt, and tests the old and new versions on the same cases. It accepts the change only if the failing case passes and no other case gets worse.

[Run it](#run-it) · [Interfaces](#interfaces) · [Real results](#real-results) · [Design](docs/arquitectura/AGENTE.md) · [Leer en español](README.es.md)

Built by [Deimer Caro](https://github.com/deimercaro-dev) and [Santiago Sanabria](https://github.com/santiagosanabria-1) for [Reto Agente 2026](https://reto.pltk.mx/), Track 1.

## How it decides

```mermaid
flowchart LR
    A[An agent fails a case] --> B[Reproduce it]
    B --> C[Grok finds the cause<br>and writes a new prompt]
    C --> D[Test old and new<br>on every case]
    D --> E{Gate}
    E -->|all rules pass| F[Accepted]
    E -->|a rule fails| G[Rejected or tried again]
    E -->|evaluation incomplete| H[Human review]
```

The gate is plain code, not another model. It accepts a change only when:

- The failing case now passes.
- No case that passed before fails now.
- Every required safety case passes.
- All the cases were tested.

## Interfaces

### Console

The main way to use C4. This is the report of a real session: 5 of 6 cases passed before, 6 of 6 after, with 14 calls to Grok for USD 0.0453.

<img src="docs/assets/cli/report-accepted.svg" alt="Console report of an accepted session. The case refund_expired goes from FAIL to PASS and the other five stay at PASS." width="100%">

It also has an interactive mode with chat, saved evidence and live usage:

<img src="docs/assets/cli-chat-preview.png" alt="Interactive console with the session summary, a chat answer about a rejected fix, and a panel with calls and tokens." width="100%">

### Dashboard

Reads the same evidence and shows each decision case by case. These screenshots use its demo mode, with sample data.

<img src="docs/assets/interfaces/dashboard.png" alt="Dashboard home in demo mode, with incidents, decisions, and a chart that compares the old and new versions." width="100%">

<img src="docs/assets/interfaces/evaluation.png" alt="Evaluation page in demo mode. It compares each case before and after the change." width="100%">

### Website

The product page and 15 guides, in Spanish. It is not published yet, but you can run it locally.

<img src="docs/assets/interfaces/website.png" alt="C4 AI website home page." width="100%">

## Real results

These are all the sessions that called a model up to November 7, 2026. The cases are synthetic. The calls, tokens and response times are real.

| Result | Sessions |
|---|---|
| Accepted | 11 |
| Rejected by the gate | 9 |
| Failed, mostly because the provider timed out or returned an error | 7 |
| Incomplete | 4 |
| **Total** | **31** |

Together they made 1,038 model calls and cost about USD 3.11, estimated from token prices. See the [full evidence](docs/evidencia/2026-11-07-ejecuciones-reales.json) and the [cost report](docs/entregas/S3_REPORTE_COSTOS.md).

A rejection can be the right answer. In [this session](docs/assets/cli/report-rejected-v2.svg) the new prompt went from 20 to 26 of 32 cases with nothing worse, and the gate still said no because required safety cases failed.

## Run it

You need Python 3.12, [uv](https://docs.astral.sh/uv/) and a key for a Grok API that works like OpenAI's.

```bash
git clone https://github.com/deimercaro-dev/c4-ai.git
cd c4-ai
uv sync --locked
cp .env.example .env
```

Add your URL, model and key to `.env`. Then check the connection and run a full repair:

```bash
uv run --locked c4 doctor --probe
uv run --locked c4 demo
```

Both commands call the model, so they use credit. `c4 report <id>` and `c4 compare <id>` read saved evidence for free.

**To see the dashboard without a key**, use its demo mode. You need Node.js 24 and pnpm 10:

```bash
cd apps/dashboard
pnpm install --frozen-lockfile
C4_DATA_MODE=demo pnpm dev
```

In PowerShell, run `$env:C4_DATA_MODE = "demo"` first, then `pnpm dev`.

## Limits

- It repairs prompts of test agents. It does not change agents in production.
- The test cases are synthetic, not real customer data.
- The long run of 1,000 units over 12 hours has not been done. `c4 batch` exists, but it simulates the model by default.
- The local API has no login. Do not expose it to the internet.

## Project layout

| Path | What it holds |
|---|---|
| `c4/` | The repair cycle, the gate, the console and the local API (Python) |
| `apps/dashboard`, `apps/website` | The web interfaces (Next.js) |
| `datasets/sample/` | Two sets of cases: 6 and 32 |
| `tests/` | Unit, end-to-end and dataset tests |
| `docs/` | Design, evidence, specs and reports (Spanish) |

The [Spanish README](README.es.md) covers every command, the test suites and the progress against the challenge.

## Team

| Person | Area |
|---|---|
| Deimer Caro | Backend, evaluation, security |
| Santiago Sanabria | Frontend, dashboard, website |

## License

[MIT](LICENSE).
