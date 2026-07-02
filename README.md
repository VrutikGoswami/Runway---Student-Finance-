<div align="center">

# 🛰️ Runway

**Know exactly how long your money will last.**

A personal finance tracker built for students with irregular, variable income — inspired by the startup term *runway*: how many days you have before you hit zero.

![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white)
![Recharts](https://img.shields.io/badge/Recharts-FF6384?style=for-the-badge&logo=chart.js&logoColor=white)
![License: MIT](https://img.shields.io/badge/License-MIT-39ff14?style=for-the-badge)

[Live Demo](#) · [Report Bug](../../issues) · [Request Feature](../../issues)

</div>

---

## The problem

Most budgeting apps assume a steady paycheck. Students don't have one. Income comes in lumps — a shift here, a freelance gig there, a financial-aid disbursement that has to stretch across an entire semester. A single monthly-average number hides that reality and makes it hard to answer the only question that actually matters:

> **"How long until I run out of money?"**

**Runway** answers exactly that. It calculates your *runway* — `balance ÷ daily burn rate` — and puts that number front and center, so you always know where you stand.

## Screenshots

<!-- Replace these with real screenshots or a GIF once the app is running.
     A short screen-recording of the dashboard is the single best addition here. -->
The project dashboard and cashflow tracker are included as screenshots.


<img width="1861" height="705" alt="image" src="https://github.com/user-attachments/assets/271b4ea1-00e2-484e-b9a4-551cd311d3a2" />
<img width="1843" height="892" alt="image" src="https://github.com/user-attachments/assets/2db5fd2f-b8d6-4bdf-bd64-59b3f2144c67" />


## Features

- **📉 Runway countdown** — a live "days of runway left" metric as the centerpiece of the dashboard.
- **💸 Variable-income aware** — track multiple income sources (part-time work, freelance, allowance, scholarships, aid) with a rolling average that smooths out lumpy weeks.
- **🎓 Lump-sum mode** — mark a large deposit (like financial aid) as "make this last until [date]" and let Runway pace it out for you.
- **⚡ Fast expense logging** — one-tap quick-add with student-friendly categories.
- **📊 Futuristic visualizations** — glowing neon cashflow charts, a radial category breakdown, and a burn-rate gauge.
- **🤖 AI projections & goals** — set savings goals and get on-pace forecasts, affordability checks, and "what if" scenario modeling.
- **🔥 Streaks & accountability** — daily-logging streaks with a one-day "freeze" to keep the habit alive.
- **🌙 Night mode** — dark-first design with a light-mode toggle.
- **🔒 Private by default** — all data is stored locally in your browser. No accounts, no bank linking.

## Tech stack

- **Frontend:** React (SPA) + Hooks
- **Styling:** Tailwind CSS
- **Charts:** Recharts
- **Persistence:** Browser `localStorage`
- **AI projections:** deterministic statistical forecasting, with an optional hook for an LLM API
- **Typography:** JetBrains Mono — a retro-coding, synthwave-terminal aesthetic

## Getting started

### Prerequisites
- [Node.js](https://nodejs.org/) (v18 or later) and npm

### Installation

```bash
# Clone the repository
git clone https://github.com/VrutikGoswami/runway.git

# Move into the project directory
cd runway

# Install dependencies
npm install

# Start the development server
npm run dev
```

Then open the local URL printed in your terminal (typically `http://localhost:5173`).

> **Note:** Adjust the commands above to match your setup if you're not using Vite.

## Roadmap

- [x] Variable-income tracking with rolling averages
- [x] Runway dashboard & burn-rate calculation
- [x] Expense logging with quick-add
- [x] Futuristic charts + night mode
- [x] Logging streaks with streak-freeze
- [ ] AI savings goals & affordability checks
- [ ] Subscription detector
- [ ] Semester/term-based budgeting
- [ ] Roommate expense splitting

_See the [open issues](../../issues) for a full list of proposed features._

## Design philosophy

Runway is meant to feel like a **cockpit dashboard for your money** — dark canvas, monospace type, neon accents, glowing chart lines, and a subtle grid. The retro-coding aesthetic keeps it playful, while the runway metric keeps it genuinely useful.

## License

Distributed under the MIT License. See `LICENSE` for details.

## Contact

**Vrutik Goswami** — vrutikgoswami2@gmail.com

Project link: [https://github.com/VrutikGoswami/runway](https://github.com/VrutikGoswami/runway)

---

<div align="center">
Built with ☕ and a shrinking bank balance.
</div>
