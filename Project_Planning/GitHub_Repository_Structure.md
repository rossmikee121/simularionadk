# GitHub Repository Structure & Setup Guide
## Smart Factory: Make in India Simulator

This document defines the standard directory structure, branching strategy, and initial setup commands for the development team.

---

## 1. Repository Initialization Commands

Run these commands in your terminal to set up the project skeleton:

```bash
# Create project directory
mkdir smart-factory-bharat
cd smart-factory-bharat

# Initialize Git
git init

# Create React + TypeScript app using Vite (faster than CRA)
npm create vite@latest . -- --template react-ts

# Install core dependencies
npm install @reduxjs/toolkit react-redux recharts react-router-dom i18next react-i18next lucide-react clsx tailwind-merge

# Install dev dependencies
npm install -D tailwindcss postcss autoprefixer @types/node vitest jsdom eslint prettier

# Initialize Tailwind
npx tailwindcss init -p

# Create directory structure
mkdir -p src/{engine,components/{layout,floor,office,boardroom,reports},store,data,hooks,utils,locales}
mkdir -p public/{assets,sounds}
mkdir -p tests/{unit,integration}

# Create initial files
touch src/engine/math.ts
touch src/store/store.ts
touch src/data/constants.json
touch src/locales/en.json
touch src/locales/hi.json

# Initial commit
git add .
git commit -m "chore: initial project setup with React+TS+Tailwind"

# Create main branches
git branch -M main
git branch develop
git push -u origin main
```

---

## 2. Directory Structure

```
smart-factory-bharat/
├── .github/
│   └── workflows/
│       ├── ci.yml              # Continuous Integration (Tests & Lint)
│       └── deploy.yml          # Auto-deploy to Vercel/Netlify
├── public/
│   ├── assets/                 # Images, icons, maps
│   └── sounds/                 # SFX for events (success, error, alert)
├── src/
│   ├── engine/                 # CORE GAME LOGIC (No UI here)
│   │   ├── math.ts             # All formulas (OEE, Takt, ROI, PLI)
│   │   ├── simulation.ts       # Turn resolution logic
│   │   ├── eventSystem.ts      # Random event generator
│   │   └── types.ts            # TypeScript interfaces for game state
│   ├── components/             # React UI Components
│   │   ├── layout/             # Header, Footer, Navigation
│   │   ├── floor/              # Operations view components
│   │   ├── office/             # BPA upgrade components
│   │   ├── boardroom/          # MPA project components
│   │   └── reports/            # Charts and graphs
│   ├── store/                  # Redux State Management
│   │   ├── store.ts            # Store configuration
│   │   ├── slices/
│   │   │   ├── gameSlice.ts    # Global state (cash, month, morale)
│   │   │   ├── operationsSlice.ts
│   │   │   ├── bpaSlice.ts
│   │   │   └── mpaSlice.ts
│   │   └── hooks.ts            # Typed useSelector/useDispatch
│   ├── data/                   # Static JSON content
│   │   ├── constants.json      # Game balance numbers
│   │   ├── upgrades.json       # BPA items database
│   │   ├── projects.json       # MPA projects database
│   │   └── events.json         # Random events database
│   ├── hooks/                  # Custom React hooks
│   │   ├── useGameLoop.ts      # Handles turn progression
│   │   └── useLocalization.ts  # Language switching
│   ├── locales/                # i18n Translation files
│   │   ├── en.json             # English translations
│   │   └── hi.json             # Hindi translations
│   ├── utils/                  # Helper functions
│   │   ├── formatters.ts       # Currency (₹), Date, % formatting
│   │   └── storage.ts          # LocalStorage/IndexedDB helpers
│   ├── App.tsx                 # Main app component with routing
│   ├── main.tsx                # Entry point
│   └── index.css               # Tailwind imports
├── tests/
│   ├── unit/                   # Jest/Vitest tests for math engine
│   └── integration/            # Component tests
├── .eslintrc.cjs
├── .prettierrc
├── .gitignore
├── index.html
├── package.json
├── tailwind.config.js
├── tsconfig.json
└── README.md
```

---

## 3. Branching Strategy (Git Flow)

| Branch | Purpose | Protection Rules |
| :--- | :--- | :--- |
| `main` | Production-ready code (auto-deployed) | Require PR + 2 approvals + CI pass |
| `develop` | Integration branch for next release | Require PR + 1 approval + CI pass |
| `feature/*` | Individual features (e.g., `feature/bpa-engine`) | None |
| `bugfix/*` | Critical fixes (e.g., `bugfix/pli-calculation`) | None |
| `release/v*` | Release preparation (e.g., `release/v1.0`) | None |

**Workflow:**
1.  Developer creates branch from `develop`: `git checkout -b feature/ops-engine develop`
2.  Work on feature, commit often.
3.  Push branch: `git push origin feature/ops-engine`
4.  Create Pull Request to `develop`.
5.  After review & merge, delete feature branch.
6.  When ready to release, branch `release/v1.0` from `develop`, test, then merge to `main` and `develop`.

---

## 4. Key Configuration Files

### A. `src/engine/types.ts` (Core Interfaces)
```typescript
export interface GameState {
  month: number;
  cash: number;
  morale: number; // 0-100
  level: 'workshop' | 'cluster' | 'sez';
}

export interface Machine {
  id: string;
  name: string;
  baseCycleTime: number; // seconds
  oee: number; // 0-1
  queueSize: number;
  isBottleneck: boolean;
}

export interface BPAUpgrade {
  id: string;
  name: string;
  costOneTime: number;
  costMonthly: number;
  efficiencyGain: number;
  riskFactor: number;
  jugaadAvailable: boolean;
}

export interface MPAProject {
  id: string;
  name: string;
  totalBudget: number;
  durationMonths: number;
  progress: number; // 0-100
  burnRate: number;
  riskLevel: 'low' | 'medium' | 'high';
}
```

### B. `src/data/constants.json` (Game Balance)
```json
{
  "currency": "INR",
  "hourlyWage": 150,
  "materialCostPerUnit": 500,
  "sellingPricePerUnit": 1200,
  "pliThresholdRevenue": 50000000,
  "pliPercentage": 0.04,
  "bankInterestRate": 0.12,
  "jugaadCostMultiplier": 0.4,
  "jugaadRiskMultiplier": 3.0,
  "workingHoursPerMonth": 160
}
```

### C. `.github/workflows/ci.yml` (CI Pipeline)
```yaml
name: CI

on: [push, pull_request]

jobs:
  test-and-lint:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - uses: actions/setup-node@v3
        with:
          node-version: '18'
      - run: npm ci
      - run: npm run lint
      - run: npm run test
```

---

## 5. Development Environment Setup

**Prerequisites:**
- Node.js v18+
- Git
- VS Code (recommended) with extensions: ESLint, Prettier, Tailwind CSS IntelliSense

**Setup Steps:**
1.  Clone repo: `git clone <repo-url>`
2.  Install deps: `npm install`
3.  Run dev server: `npm run dev`
4.  Run tests: `npm run test`
5.  Build for production: `npm run build`

---

## 6. Deployment Strategy

**Platform:** Vercel (Recommended for React apps)
**Configuration:**
- Connect GitHub repo to Vercel.
- Set build command: `npm run build`
- Set output directory: `dist`
- Enable Preview Deployments for every PR to `develop`.
- Auto-deploy `main` to production URL.

**Fallback:** Netlify or GitHub Pages.

---

## 7. Security & Best Practices

- **API Keys:** Never commit `.env` files. Use `.env.example` as template.
- **Dependencies:** Run `npm audit` weekly.
- **Code Quality:** Enforce ESLint rules strictly.
- **Type Safety:** No `any` types allowed in `src/engine/`.
- **Performance:** Lazy load heavy chart libraries (Recharts) only when needed.
