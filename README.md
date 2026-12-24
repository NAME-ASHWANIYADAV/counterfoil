# Counterfoil

**Named humans decide. Agents do the rest. Done means confirmed.**

Team Init to Win It's prototype for TBO VoyageHack 4.0, Problem Statement 2: an AI-native HR services platform (Unstop topic: Darwin box Automation).

When someone joins or leaves TBO, one HR event turns into work in other teams' systems: an IT ticket, an account, an access card, an e-signature, a payroll release. Counterfoil does that follow-up work. Agents run the routine steps. The decisions that matter, such as accepting a resignation or releasing final pay, stay with a named person who signs exactly what they approve. A step counts as done only when the other team's system shows the change in its own record, and every step leaves a signed receipt that an auditor can re-check offline.

We built it that way because a success reply proves very little. Systems do answer "201 Created" and save nothing. An agent that trusts the reply marks the step done, and the mistake shows up weeks later as an ex-employee whose login still works, or final wages that never went out while the legal two-working-day clock ran.

## Links

| What | Where |
|---|---|
| Live product | https://counterfoilfrontend.vercel.app/ (pick a demo persona at sign-in) |
| Demo video, 5 min | https://youtu.be/M0mzLsTeiVQ |
| Click-through walkthrough | [backend/DEMO.md](backend/DEMO.md) |

## What is in this repository

| Folder | What it is |
|---|---|
| [`backend/`](backend) | The whole runnable product: a Go service that holds the HR journeys, the warrant path, the receipts, the signer, the stand-in systems and the server-rendered web interface. Start with [backend/README.md](backend/README.md). |
| [`frontend/`](frontend) | The Vercel front door: a same-origin proxy to the backend (`vercel.json`) and a copy of the interface source (`ui/`) for review. See [frontend/README.md](frontend/README.md). |

The interface is rendered by the backend on purpose. The pages read the same receipts the audit reads, so there is one binary, no build step and no separate API to drift out of sync. `frontend/ui/` mirrors `backend/internal/webapp/`; the backend copy is the one that ships.

## Run it

You need Go 1.25 or newer on Windows, macOS or Linux. No database and no Node.

```
git clone https://github.com/NAME-ASHWANIYADAV/counterfoil
cd counterfoil/backend
go run ./cmd/cfoil demo -reset
```

That starts three processes and clears old demo data:

| Process | Address | What it is |
|---|---|---|
| `cfoil` | http://localhost:7070 | the product: chat, approvals, case room, clocks, controls, audit room |
| `cfoil-signer` | http://localhost:7071 | a separate process that alone holds the checkpoint signing key |
| `cfoil-mocks` | http://localhost:7072 | stand-ins for the other teams' systems, labelled as ours, each with a "lie mode" |

Open http://localhost:7070 and follow [backend/DEMO.md](backend/DEMO.md); the full journey takes about seven minutes. Sign-in is a persona picker, and a PIN (listed in [backend/rules/users.json](backend/rules/users.json)) is asked only at decisions.

The AI agent needs an Anthropic API key: copy `backend/.env.example` to `backend/.env` and set `CFOIL_AI_API_KEY`. Without a key the product still runs on its rules and says so on screen.

## Check our numbers yourself

All of these run offline, inside `backend/`, with no account or network:

```
go run ./cmd/cfoil drills      # every edge-case drill: 80 of 80 pass
go run ./cmd/cfoil faults      # 0 duplicate actions in 1040 retry runs; 260 of 260 false success replies caught
go run ./cmd/cfoil metrics     # regenerates docs/METRICS.md with method and inputs for each figure
go test ./...                  # the full test suite
```

[backend/docs/METRICS.md](backend/docs/METRICS.md) has every figure with the command that produced it. These measure this prototype on synthetic data, not TBO's systems.

## The four journeys

| Journey | What Counterfoil does | Who decides |
|---|---|---|
| Joiner readiness | From the Darwinbox joiner record: laptop ticket, account created disabled, seat and access card in Admin's sheet, welcome mail, account enabled on the joining date | No decision is taken for a person |
| Offer e-signature | An approved offer becomes a DocuSign envelope; signing, decline, expiry and corrections are read back and written to the HR record | HR Admin, to extend, change or withdraw an offer |
| Birthdays and anniversaries | One greeting per person and a Teams digest, from HR-approved templates, opt-outs respected | No decision needed |
| Exit and final settlement | Resignation to full and final: notice and last day, clearance, access revoked and confirmed, settlement staged and released to payroll | The manager accepts; the payroll approver releases the money |

HR can also change rules or add a new journey as data, and a second person must confirm the exact change before it goes live.

## How it is built

Every change Counterfoil makes in another system goes through the same path. A policy gate checks the reserved list, the kill switch and, for a reserved decision, the approver's signed mandate. The intent is written to disk before anything is sent, so a crash is settled by reading the target, never by sending twice. The request goes out once, with an idempotency key and our reference. Then Counterfoil reads the target's own record by that reference. Confirmed means done; anything else goes to the in-doubt queue with a named owner and the evidence.

The AI reads, drafts and stages. Rules compute dates, money and approvers, and the model never decides a reserved step. The provider is Anthropic Claude (Claude Haiku 5.5 by default) through the official Go SDK, used as a tool-calling agent in the leaver's chat and for drafting in-doubt investigation summaries.

The full design, with the evidence levels, the reserved list, the fault model and the extension model, is in [backend/README.md](backend/README.md). [backend/docs/DEVELOPER_GUIDE.md](backend/docs/DEVELOPER_GUIDE.md) shows how to add a new journey or a new outside system.

## What is real and what is not

The product runs end to end. The other teams' systems (Darwinbox, Zoho Desk, Microsoft Entra, Outlook, Teams, the Admin sheet, DocuSign, MYND payroll) are stand-ins we built from each vendor's public API documentation. Real adapters for six of them are built and tested against vendor-shaped doubles but are not connected to any account; Darwinbox and MYND have no real adapter yet. Connecting TBO's real accounts is the next step.

Every person and employee record in the demo is synthetic, and no TBO logo or mark is used. Statutory rules in the demo are fixtures flagged `needs_legal_confirmation`, not legal advice.

## Deployment

The live product runs as two services: the `backend/` folder as a Docker service on Render, and the `frontend/` folder on Vercel, which proxies every path to Render on the same origin so sessions and forms work without CORS. The steps are in [backend/README.md](backend/README.md#deploying-on-render-free-tier).

## Team

Team Init to Win It: Sonal Verma (lead), Ashwani Yadav, Arpita, Vaibhav Gupta, Lakshay Bansal.

Claude (Claude Code) was used for research, drafting and writing this prototype's code under the team's direction. The two original repositories, [counterfoil_backend](https://github.com/NAME-ASHWANIYADAV/counterfoil_backend) and [counterfoil_frontend](https://github.com/NAME-ASHWANIYADAV/counterfoil_frontend), are combined here with their full history.
