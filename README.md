# Recheck

> [!NOTE]
> **This is a fork.** The original, [evanpoulson/re-check](https://github.com/evanpoulson/re-check), is our team's [Hack the Change 2026](https://hack-the-change-2026.devpost.com/) submission, so it stays as submitted. This copy only changes the README. The code is the same.

Patients can get worse while they wait in an emergency department. Recheck lets patients and companions report changes from a phone, or from a hardware pager if they don't have one, and gives staff a ranked list of who needs another look before the first assessment.

| Staff review worklist | Patient check-in |
| :---: | :---: |
| <img src="docs/design/previews/worklist-desktop.png" alt="Review worklist showing an urgent chest pain report and a missed check-in, ordered by review priority" width="560"> | <img src="docs/design/previews/check-in-phone.png" alt="Patient check-in screen on a phone with a Start check-in button and an I need help now button" width="200"> |

## How it works

1. A triage nurse enrols the visit and gives the patient a QR code, or a pager.
2. The patient or a companion answers short check-ins or reports a concern. Follow-up questions depend on the complaint and earlier answers.
3. Rules turn worrying answers into one review task per visit, ranked by urgency.
4. Staff screens update live. Missed check-ins and unacknowledged urgent tasks go to the charge nurse.
5. Timers open check-ins on a schedule set by the triage level, and send Web Push reminders when one is due.

## Architecture

```mermaid
flowchart LR
  phone["Patient or companion phone<br/>QR link, no account"]
  pager["Arduino UNO Q pager<br/>OLED, 3 buttons, LEDs, buzzer"]
  staff["Staff browser<br/>Auth0 sign-in"]
  web["web<br/>React + Vite"]
  api["api<br/>FastAPI: contract, rules, timers"]
  db[("PostgreSQL + TimescaleDB<br/>Tiger Cloud")]
  qb["question-bank<br/>FHIR Questionnaire, CEDIS map"]
  ahs["AHS wait-times feed"]

  phone --> web
  staff --> web
  web -- "/api" --> api
  pager -- "/api/pager over Wi-Fi" --> api
  api -- "Server-Sent Events" --> web
  api -- "Web Push reminders" --> phone
  api --> db
  qb --> api
  ahs -- "poller" --> api
```

| Part | What it does |
| --- | --- |
| [`web/`](web/README.md) | React, Vite and Tailwind screens for patients and staff: check-in in 15 languages, triage board, physician worklist, visit pages, charge nurse escalations and handover |
| [`api/`](api/README.md) | FastAPI service. A Pydantic contract generates the web app's TypeScript types. Holds the rules, the check-in and escalation timers, Web Push, the synthetic cohort and the AHS wait-time poller. |
| [`db/`](db/README.md) | PostgreSQL with TimescaleDB on Tiger Cloud. Reports, vitals and wait snapshots are hypertables, and writes are audited. No names or health numbers. |
| [`question-bank/`](question-bank/README.md) | The questions as FHIR R4 resources, with branching follow-ups chosen by complaint group and CEDIS code |
| [`pager/`](pager/README.md) | The Arduino pager for patients without a usable phone (below) |
| [`auth0/`](auth0/README.md) | Staff sign-in. Patients sign in with the visit's QR token instead. |
| [`infra/`](infra/README.md), [`deploy/`](deploy/README.md) | Terraform on AWS EC2, Docker Compose, Caddy for HTTPS, and a GitHub Actions deploy |

## The pager

Not every patient has a phone with battery and data. The pager is a three-button device built on an Arduino UNO Q that gives them the same check-in. Its reports go through the same rules, tasks and staff screens as phone reports.

- **Hardware:** a 1.3" 128x64 OLED on the Qwiic port, LEFT, CONFIRM and RIGHT buttons, red and green LEDs, and a buzzer. No soldering.
- **Two halves:** the STM32 side ([`sketch/sketch.ino`](pager/sketch/sketch.ino)) draws the screen, reads the buttons and drives the lights. The Linux side ([`python/main.py`](pager/python/main.py)) runs the pages and the check-in, and polls the API.
- **Same check-in as the phone:** every question from the bank fits an 8x21 character screen, including tick lists, the 0 to 10 pain scale and the circle-counting check. The STM32 side times that check, so a busy Linux side can't stretch it. Urgent warning signs send at once.
- **Lights and sound:** green confirms each press and each delivered report. Red blinks with a beep when a check-in is due or the patient is called to the desk, and stays on when the connection drops.
- **Works without a server:** a stub answers exactly as the API does, so the pager runs on a laptop as a simulator or on the board before the backend is up.

[`pager/README.md`](pager/README.md) has the wiring, the screens and the testing steps.

## Run it

The web app runs on mock data, with no API or database:

```sh
cd web
npm install
npm run dev   # http://localhost:5173
```

The pager runs in a terminal, against its stub:

```sh
cd pager/python
python main.py   # a = LEFT, s = CONFIRM, d = RIGHT, then Enter
```

For the full stack, see [`api/`](api/README.md), [`db/`](db/README.md) and [`infra/`](infra/README.md).

## Limits

This is a hackathon prototype. It uses only synthetic visits, and its questions, rules and deadlines are demo values without clinical approval. It is meant to run next to Connect Care, which stays the clinical record.

## Team

[Evan Poulson](https://github.com/evanpoulson), [Febricant](https://github.com/Febricant), [Greenpitbulll](https://github.com/Greenpitbulll), [Jennifer Ebose](https://github.com/JenniferEbs) and [Muhammad Yasir Khan](https://github.com/YasirKhan36).
