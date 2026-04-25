# Curiosity Engine

Your personal learning companion — built around how YOU think.

Two modes:
- **Curiosity Mode** — Socratic professor who asks before telling. Every observation goes to your Map.
- **Exam Mode** — Physical intuition first, formula second, exam tip always.
- **Visualize** — See atoms, quantum waves, molecules at scales the naked eye cannot.
- **Map** — Your growing personal map of everything you've wondered about.

---

## Setup (5 minutes)

### Step 1 — Get an Anthropic API key
1. Go to [console.anthropic.com](https://console.anthropic.com)
2. Sign up / log in
3. Go to API Keys → Create Key
4. Copy the key (starts with `sk-ant-...`)

### Step 2 — Install Node.js (if not installed)
Download from [nodejs.org](https://nodejs.org) — get the LTS version

### Step 3 — Set up the project
Open a terminal in this folder and run:

```bash
npm install
```

### Step 4 — Add your API key
Create a file called `.env.local` in this folder with:

```
ANTHROPIC_API_KEY=sk-ant-your-key-here
```

Replace `sk-ant-your-key-here` with your actual API key.

### Step 5 — Run it
```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

---

## Deploy to Vercel (free, online forever)

1. Go to [vercel.com](https://vercel.com) and sign up with GitHub
2. Push this folder to a GitHub repository
3. In Vercel: New Project → Import your repo
4. Add Environment Variable: `ANTHROPIC_API_KEY` = your key
5. Deploy

Your app will be live at `yourproject.vercel.app`

---

## How to use

**Curiosity Mode:**
- Tell it what you observed today. Anything.
- It will ask you questions before giving answers.
- Works like the Socratic conversations you've been having.
- Every question you ask gets auto-saved to your Map.

**Exam Mode:**
- Say the topic: "Explain Kirchhoff's laws" or "What is moment of inertia"
- Gets physical intuition first, formula second, exam tip at end.

**Visualize:**
- Type anything: "electron orbital in hydrogen", "quantum tunneling", "crystal lattice"
- See it rendered at atomic/quantum scale.
- Click suggestions for ideas.

**Map:**
- See all your observations from Curiosity Mode.
- Click any node to expand and see connections.
- Your map grows over time — tracks how your perspective evolves.

---

## Your API costs

- Each message costs roughly ₹0.10–0.50
- Visualizations cost a bit more (longer responses)
- Very affordable for daily use
- Monitor usage at console.anthropic.com

---

Built for a BTech 1st year student who learns by wondering, not by receiving.
