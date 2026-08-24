# Umesh Shrivastava - AI & Voice Solutions Architect Portfolio

A modern, high-converting portfolio website for **Umesh Shrivastava**, showcasing expertise in:
- 📞 **AI Calling & Telephony Agents** (Vapi.ai, Retell, Twilio, ElevenLabs)
- 🤖 **Autonomous AI Multi-Agent Swarms** (LangGraph, CrewAI, AutoGen)
- 💬 **Information & Support Agents** (RAG, Pinecone, ChromaDB, Zero-Hallucination)
- 🌐 **Modern Full-Stack Web Development** (React, TypeScript, Next.js, Tailwind CSS, FastAPI)

---

## 🚀 Live Features
- **Interactive Voice Agent Sandbox**: Live in-browser telephony simulation with audio waves, speech synthesis, and real-time CRM tool execution.
- **AI State Architecture Pipeline**: Interactive breakdown of speech ingestion, guardrails, LLM reasoning, and dynamic RAG.
- **Case Studies**: Real-world metrics and tech architectures across healthcare, SaaS, and lead generation.
- **Interactive Proposal Booking**: High-converting contact form with service picker, WhatsApp direct connect, and confetti celebration.
- **White & Blue Theme**: Modern clean design with subtle glassmorphism and oceanic glowing accents.

---

## 🛠️ Local Development

To run the project locally on your machine:

```bash
# 1. Navigate to the project directory
cd umesh-portfolio

# 2. Install dependencies (if not already done)
npm install

# 3. Start development server
npm run dev
```

Open [http://localhost:5173](http://localhost:5173) in your browser.

---

## ☁️ How to Deploy to Vercel (2 Simple Options)

### Option 1: One-Click Deploy via GitHub & Vercel Dashboard (Recommended)
1. Push this folder to a GitHub repository:
   ```bash
   git init
   git add .
   git commit -m "feat: portfolio website for Umesh Shrivastava"
   git branch -M main
   git remote add origin https://github.com/YOUR_USERNAME/umesh-portfolio.git
   git push -u origin main
   ```
2. Go to [vercel.com](https://vercel.com) and log in.
3. Click **"Add New Project"** -> **"Import Git Repository"**.
4. Select `umesh-portfolio`. Vercel will automatically detect **Vite** as the framework.
5. Click **Deploy**. Your website will be live worldwide on a `.vercel.app` domain in ~30 seconds!

---

### Option 2: Deploy Directly via Vercel CLI
You can also deploy straight from your terminal using Vercel CLI:
```bash
# Run inside the umesh-portfolio directory:
npx vercel
```
- Follow the prompt (Select your Vercel account, confirm project name, press Enter for defaults).
- When ready for production:
```bash
npx vercel --prod
```

---

## 📁 Directory Structure
```
umesh-portfolio/
├── public/
│   ├── images/
│   │   ├── umesh-hero.jpg      # Hero photo (Indoor formal)
│   │   └── umesh-about.jpg     # About photo (Outdoor suit)
│   └── favicon.svg
├── src/
│   ├── components/
│   │   ├── Navbar.tsx          # Navigation bar with live hire status
│   │   ├── Hero.tsx            # Hero section with rotating titles & photo
│   │   ├── Services.tsx        # 4 Core specialties
│   │   ├── VoiceSimulator.tsx  # Interactive live Voice Agent sandbox
│   │   ├── AgentWorkflow.tsx   # AI pipeline visualizer
│   │   ├── Projects.tsx        # Case studies & metrics
│   │   ├── About.tsx           # Bio & executive portrait
│   │   ├── TechStack.tsx       # Curated tech stack matrix
│   │   ├── Process.tsx         # 4-step workflow
│   │   ├── Testimonials.tsx    # Client reviews
│   │   ├── Contact.tsx         # Proposal inquiry form
│   │   └── Footer.tsx          # Footer & links
│   ├── data/
│   │   └── portfolioData.ts    # Centralized data store
│   ├── App.tsx
│   ├── index.css
│   └── main.tsx
├── vercel.json                 # Vercel configuration
├── package.json
└── tailwind.config.js
```
