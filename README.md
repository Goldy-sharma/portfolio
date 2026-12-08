
---

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| `HTML5 / CSS3` | Structure & Styling |
| `Vanilla JavaScript` | Core Logic |
| `Three.js (r128)` | 3D Rendering & WebGL |
| `GSAP` | Scroll Animations |
| `Google Fonts` | Inter & Space Grotesk |

---

## 📁 Project Structure

```
goldy-sharma-portfolio/
├── index.html          # Main portfolio file (single-file app)
├── .gitignore          # Git ignore rules
├── .env.example        # Environment variable template
├── package.json        # Dependencies (if using dev server)
├── vite.config.ts      # Vite configuration
├── tsconfig.json       # TypeScript config
└── src/
    ├── App.tsx
    ├── main.tsx
    └── index.css
```

---

## 🚀 Getting Started

### Prerequisites

- [Node.js](https://nodejs.org/) v18+
- npm or yarn

### Installation

```bash
# 1. Clone the repository
git clone https://github.com/your-username/goldy-sharma-portfolio.git

# 2. Navigate into the project
cd goldy-sharma-portfolio

# 3. Install dependencies
npm install

# 4. Set up environment variables
cp .env.example .env.local
```

### Environment Setup

Open `.env.local` and fill in your values:

```env
GEMINI_API_KEY=your_api_key_here
APP_URL=http://localhost:3000
```

> ⚠️ **Never commit `.env.local` to GitHub.** It is already listed in `.gitignore`.

### Run Locally

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

### Build for Production

```bash
npm run build
```

---

## 🔒 Hiding Sensitive Keys — Security Guide

This project uses environment variables to protect API keys. Follow these rules:

### ✅ What's safe to commit

| File | Commit? | Reason |
|---|---|---|
| `.env.example` | ✅ Yes | Template only, no real keys |
| `index.html` | ✅ Yes | No secrets inside |
| `vite.config.ts` | ✅ Yes | Config only |
| `.gitignore` | ✅ Yes | Required |

### ❌ What to NEVER commit

| File | Reason |
|---|---|
| `.env` | Contains real API keys |
| `.env.local` | Your local secrets |
| `.env.production` | Production secrets |
| `node_modules/` | Auto-generated, too large |

### Your `.gitignore` (already configured)

```gitignore
# Dependencies
node_modules/

# Build outputs
build/
dist/
coverage/

# Environment Variables — NEVER commit these
.env
.env.local
.env.development
.env.production
.env*.local

# OS Files
.DS_Store
*.log

# Keep the example template
!.env.example
```

### VS Code Tips

Install the [DotENV extension](https://marketplace.visualstudio.com/items?itemName=mikestead.dotenv) in VS Code for `.env` syntax highlighting.

To verify a file won't be tracked by Git, run in the VS Code terminal:

```bash
git check-ignore -v .env.local
```

If it prints the file path — it's safely ignored. ✅

To double-check nothing sensitive is staged before pushing:

```bash
git status
git diff --cached
```

---

## 🌐 Deployment

### Deploy to Vercel (Recommended)

```bash
npm install -g vercel
vercel
```

In the Vercel dashboard → **Settings → Environment Variables**, add:

```
GEMINI_API_KEY = your_actual_key_here
APP_URL        = https://your-deployed-url.vercel.app
```

### Deploy to Netlify

1. Push repo to GitHub
2. Connect repo in [Netlify](https://netlify.com)
3. Add environment variables in **Site Settings → Environment Variables**

> 🔑 Keys added via the Vercel/Netlify dashboard are **never** exposed in your public repo.

---

## 📸 Sections

| Section | Description |
|---|---|
| **Hero** | 3D animated object, name, title, CTA |
| **About** | Bio card with skills & glassmorphism |
| **Skills** | 3D orbiting tech stack icons |
| **Projects** | Flip cards with live / GitHub links |
| **Contact** | Glowing form with validation |

---

## 🤝 Contributing

Pull requests are welcome! For major changes, please open an issue first to discuss what you'd like to change.

---

## 📄 License

This project is licensed under the **MIT License** — feel free to use it as inspiration for your own portfolio.

---

<div align="center">

Made with ❤️ by **Goldy Sharma**

[GitHub](https://github.com/your-username) • [LinkedIn](https://linkedin.com/in/your-profile) • [Portfolio](#)

</div>
