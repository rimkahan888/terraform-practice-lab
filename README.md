# Terraform 004 Practice Lab

An interactive, zero-dependency study and terminal-simulation dashboard for the **HashiCorp Certified: Terraform Associate (004)** exam—featuring 54 scenario questions across 9 topics, a collapsible split explanation drawer, and a step-by-step Terraform CLI simulator.

**Live app:** https://rimkahan888.github.io/terraform-practice-lab/

---

## Preview

### 1. Practice Grid & Explanation Panel
![Terraform 004 Practice Lab — Explain View](docs/screenshots/explain-view.png)
*Card grid of 54 challenging Terraform 004 exam questions with topic filters, mastery tracking, card-size & panel-zoom sliders, and a side panel that explains each answer as one small picture: what comes in, what the step does, and what comes out for the right and the wrong options. Below the picture, each part gets a closer look: real config and output, what changed, and why each other option is wrong.*

### 2. Step-by-Step Terminal Simulator
![Terraform 004 Practice Lab — Simulate View](docs/screenshots/simulate-view.png)
*Playable `SIMULATE` tab: guess what happens next, then watch it, scene by scene, in real Terraform CLI workflows (`init`, `plan`, `apply`, `state`, `console`, `import`, modules, workspaces, and secret handling) for every question.*

---

## Key Features

- **54 Scenario Questions across 9 Topics:** Filter by topic, *Not mastered*, or *Got wrong at least once*, with shuffle/order toggles and persistent `localStorage` progress.
- **Explain & Simulate Tabs:** Switch seamlessly (`E` / `S` or arrow keys) between a one-picture explanation (upstream, this step, downstream) and a simulated CLI run you can play.
- **Tight Cards:** Cards sit close together with no gaps, for about half the scrolling. Answered cards turn amber (lighter if you got it wrong) and stay that way until you press Reset. Switch it off in the toolbar for the original taped cards.
- **Practice & Simple Mode:** Hide answers until you pick (with a *Reveal* button), double-click any card to copy the question as plain text, or press `M` for distraction-free Simple Mode.
- **Responsive Split Layout:** Half-width side panel on wide screens, half-height bottom sheet on mobile that grows once the answer is showing, with smooth persisted zoom sliders. It opens only from its toolbar button, never by clicking a card.
- **Zero Dependencies & Safe:** Pure static HTML/CSS/JS with zero API keys, zero backend, and zero build step.

---

## Project Structure

```text
.
├── index.html                      # Complete standalone Terraform 004 Practice Lab app
├── assets/                         # Editorial backdrop photography
└── docs/screenshots/               # README preview screenshots
```

---

## Run Locally

```bash
python3 -m http.server 8000
```

Open `http://localhost:8000/`.

## Deploy

Works straight out of the box on **GitHub Pages** (`main` → `/`) or **Cloudflare Pages** (output directory `/`).
