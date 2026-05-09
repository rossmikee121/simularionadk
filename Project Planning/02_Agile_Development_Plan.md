# Agile Development Plan - Smart Factory Simulator

## Project Overview
**Methodology:** Agile Scrum with 2-week sprints  
**Total Duration:** 20 weeks (10 sprints including Sprint 0)  
**Team Size:** 4-6 FTE (Developer, Designer, Subject Matter Expert, QA)  
**Tools:** Jira/Trello, GitHub, Figma, Google Sheets

---

## Sprint 0: Foundation Setup (Weeks 1-2)
**Goal:** Establish development environment and core architecture

### User Stories
| ID | Story | Acceptance Criteria | Points |
|----|-------|---------------------|--------|
| S0-01 | As a developer, I need a React+TypeScript repo initialized so that we can start coding | Repo created on GitHub, TypeScript configured, ESLint rules set | 3 |
| S0-02 | As a developer, I need Redux store structure defined so that game state is manageable | Store slices for GameState, Machines, BPA, MPA created | 5 |
| S0-03 | As a developer, I need Excel formulas ported to TypeScript so that game logic works | All 10 core formulas tested with unit tests, 100% pass rate | 8 |
| S0-04 | As a user, I need to save/load game progress so that I can play across sessions | IndexedDB integration working, save/load tested on Chrome/Firefox | 5 |
| S0-05 | As a developer, I need CI/CD pipeline configured so that deployments are automated | Vercel auto-deploy on main branch, preview builds on PRs | 3 |

### Deliverables
- [ ] GitHub repository with initial commit
- [ ] Basic "Next Month" button that processes one turn
- [ ] Console logs showing state changes after each turn
- [ ] README with setup instructions

### Definition of Done
- Code reviewed and merged to main
- All unit tests passing
- Deployed to staging environment
- No critical bugs

---

## Sprint 1: Operations Engine Core (Weeks 3-4)
**Goal:** Implement basic factory operations with machines, queues, and OEE

### User Stories
| ID | Story | Acceptance Criteria | Points |
|----|-------|---------------------|--------|
| OP-01 | As a player, I want to see 3 machines with queue bars so that I can identify bottlenecks | Visual queue bars update every turn, longest queue highlighted in amber | 5 |
| OP-02 | As a player, I want to assign workers to machines so that I can optimize throughput | Drag-drop worker assignment, throughput recalculates immediately | 8 |
| OP-03 | As a player, I want to see OEE calculated in real-time so that I understand machine efficiency | OEE gauge shows Availability × Performance × Quality, updates per turn | 5 |
| OP-04 | As a player, I want warnings when queues overflow so that I can prevent bottlenecks | Red alert appears when queue > capacity × 2, tooltip explains issue | 3 |
| OP-05 | As a player, I want to purchase raw materials so that production doesn't stop | Inventory panel with buy/sell buttons, stockout prevents production | 5 |

### Mathematical Logic to Implement
```typescript
// Machine throughput
throughput = Math.min(machineSpeeds) * OEE;

// Queue dynamics
queue[i] += inputRate - outputRate;
if (queue[i] > capacity[i]) bottleneck = true;

// OEE calculation
availability = uptime / scheduledTime;
performance = actualSpeed / idealSpeed;
quality = goodUnits / totalUnits;
OEE = availability * performance * quality;
```

### Deliverables
- [ ] Interactive factory floor view with 3 machines
- [ ] Worker allocation system
- [ ] Real-time OEE dashboard
- [ ] Basic inventory management

---

## Sprint 2: BPA System Implementation (Weeks 5-6)
**Goal:** Add automation upgrades with ROI tracking and technical debt

### User Stories
| ID | Story | Acceptance Criteria | Points |
|----|-------|---------------------|--------|
| BPA-01 | As a player, I want to browse available BPA upgrades so that I can plan automation | Shop UI with 8 upgrades, filters by level/cost, tooltips explain effects | 5 |
| BPA-02 | As a player, I want to purchase and activate BPA tools so that I can reduce manual work | Purchase flow with confirmation, upgrade applied immediately to KPIs | 8 |
| BPA-03 | As a player, I want to see ROI calculations before buying so that I make informed decisions | ROI calculator shows payback period, NPV, monthly savings | 5 |
| BPA-04 | As a player, I want to be warned if I automate non-bottlenecks so that I don't waste money | Warning modal: "This won't increase throughput - bottleneck is elsewhere" | 3 |
| BPA-05 | As a player, I want technical debt to accumulate from jugaad solutions so that I face long-term consequences | Technical debt meter increases, random crashes occur when debt > threshold | 5 |

### BPA Upgrade Logic
```typescript
interface BPAUpgrade {
  id: string;
  name: string;
  cost: number;
  effect: (state: GameState) => void;
  roiMonths: number;
  technicalDebtImpact: number; // negative = reduces debt
}

// Example: WhatsApp Bot
whatsappBot: {
  effect: (state) => {
    state.orderProcessingTime *= 0.5; // 50% faster
    state.technicalDebt += 2; // Quick hack adds debt
  }
}
```

### Deliverables
- [ ] BPA shop interface
- [ ] 8 functional upgrades with unique effects
- [ ] ROI calculator component
- [ ] Technical debt tracking system

---

## Sprint 3: MPA Projects Module (Weeks 7-8)
**Goal:** Implement major capital projects with Gantt charts and risk management

### User Stories
| ID | Story | Acceptance Criteria | Points |
|----|-------|---------------------|--------|
| MPA-01 | As a player, I want to initiate multi-month projects so that I can expand capacity | Project initiation wizard with cost/duration/risk display | 5 |
| MPA-02 | As a player, I want to see Gantt charts for active projects so that I track progress | Interactive Gantt chart updates monthly, shows % complete | 8 |
| MPA-03 | As a player, I want to allocate contingency funds so that I can mitigate risks | Slider to set contingency %, reduces failure probability | 3 |
| MPA-04 | As a player, I want to experience S-curve cash flow so that I understand capital intensity | Monthly burn rate shown, no revenue until project completion | 5 |
| MPA-05 | As a player, I want Monte Carlo simulation for project outcomes so that I face realistic uncertainty | Random outcome based on probability, post-mortem explains result | 5 |

### MPA Risk Logic
```typescript
function calculateProjectSuccess(project: MPAProject, state: GameState): boolean {
  const baseRate = project.baseSuccessRate; // e.g., 0.85
  const complexityPenalty = project.complexity * state.teamSkillLevel;
  const mitigationBonus = project.contingencyFund / project.cost * 0.5;
  
  const successProbability = baseRate - complexityPenalty + mitigationBonus;
  return Math.random() < successProbability;
}
```

### Deliverables
- [ ] Project initiation interface
- [ ] Gantt chart visualization
- [ ] Cash flow projection graph
- [ ] Risk mitigation system
- [ ] 6 functional MPA projects

---

## Sprint 4: Events & Crisis System (Weeks 9-10)
**Goal:** Add random events with Indian context and mitigation strategies

### User Stories
| ID | Story | Acceptance Criteria | Points |
|----|-------|---------------------|--------|
| EVT-01 | As a player, I want to receive random event cards each month so that the game feels dynamic | Event card popup at start of turn, 20 unique events implemented | 5 |
| EVT-02 | As a player, I want to choose mitigation strategies so that I can minimize damage | 2-3 response options per event, each with cost/effectiveness trade-off | 8 |
| EVT-03 | As a player, I want events to have lasting consequences so that decisions matter | Some effects persist 2-3 turns (e.g., supply shortage), not just one-turn | 5 |
| EVT-04 | As a player, I want BPA/MPA investments to reduce event impacts so that preparation is rewarded | GPS tracking reduces monsoon delay impact by 50%, etc. | 3 |
| EVT-05 | As a player, I want to see an event log so that I can review what happened | Scrollable history of all events with outcomes and costs | 3 |

### Event System Logic
```typescript
const events = [
  {
    id: 'monsoon_delay',
    name: 'Monsoon Delay at Mumbai Port',
    probability: 0.15,
    impact: (state) => {
      state.rawMaterials *= 0.7; // 30% reduction
      state.logisticsCost += 50000;
    },
    mitigations: [
      { requires: 'gps_tracking_bpa', reduction: 0.5 },
      { requires: 'backup_supplier_mpa', reduction: 0.8 }
    ]
  }
];
```

### Deliverables
- [ ] 20 unique random events
- [ ] Event card UI with choices
- [ ] Mitigation strategy system
- [ ] Event history log

---

## Sprint 5: UI/UX & Data Visualization (Weeks 11-12)
**Goal:** Polish dashboards with professional charts and mobile-responsive design

### User Stories
| ID | Story | Acceptance Criteria | Points |
|----|-------|---------------------|--------|
| UI-01 | As a player, I want to see KPI trends over time so that I can spot patterns | Line charts for cash flow, OEE, morale with 12-month history | 5 |
| UI-02 | As a player, I want traffic light indicators so that I quickly understand status | Red/Amber/Green icons for all critical metrics, tooltips explain thresholds | 3 |
| UI-03 | As a mobile user, I want collapsible panels so that I can navigate on small screens | Hamburger menu, accordion sections, touch-friendly targets (44px min) | 8 |
| UI-04 | As a player, I want to switch between 3 tabs (Ops/BPA/MPA) so that I focus on one area at a time | Tab navigation with smooth transitions, state preserved when switching | 5 |
| UI-05 | As a player, I want exportable reports so that I can share results with my teacher | PDF generation with charts, KPIs, and personalized feedback | 5 |

### Visualization Components
- Recharts for line/bar charts
- D3.js for custom gauges (OEE meter)
- Responsive grid layout (CSS Grid + Tailwind)
- Dark/light mode toggle

### Deliverables
- [ ] Professional dashboard with 5+ chart types
- [ ] Mobile-responsive layout (tested on iPhone/Android)
- [ ] Tab navigation system
- [ ] PDF report generator

---

## Sprint 6: Assessment & Teacher Dashboard (Weeks 13-14)
**Goal:** Build debrief system and instructor tools

### User Stories
| ID | Story | Acceptance Criteria | Points |
|----|-------|---------------------|--------|
| ASSESS-01 | As a student, I want a detailed end-game report so that I understand my performance | Scorecard with 4 categories, personalized feedback messages | 5 |
| ASSESS-02 | As a student, I want to see where I lost money so that I learn from mistakes | Waterfall chart showing biggest cost drivers, comparison to optimal | 8 |
| ASSESS-03 | As a teacher, I want to see class averages so that I identify common struggles | Aggregated analytics dashboard, anonymized student data | 5 |
| ASSESS-04 | As a teacher, I want to export grades so that I can integrate with LMS | CSV export with rubric scores, compatible with Moodle/Canvas | 3 |
| ASSESS-05 | As a teacher, I want discussion prompts generated so that I facilitate debrief sessions | AI-generated questions based on class performance patterns | 5 |

### Scoring Algorithm
```typescript
function calculateScores(finalState: GameState): ScoreCard {
  return {
    efficiency: weightBPA(finalState.activeBPA, finalState.throughput),
    strategic: weightMPA(finalState.completedProjects, finalState.npv),
    operational: weightOps(finalState.oeeHistory, finalState.defectRate),
    sustainability: calcSustainability(finalState.energyUse, finalState.retention)
  };
}
```

### Deliverables
- [ ] End-game report card with visualizations
- [ ] Teacher analytics dashboard
- [ ] CSV/PDF export functionality
- [ ] Automated feedback generation

---

## Sprint 7: Hindi Translation & Accessibility (Weeks 15-16)
**Goal:** Make game accessible to diverse Indian students

### User Stories
| ID | Story | Acceptance Criteria | Points |
|----|-------|---------------------|--------|
| ACC-01 | As a Hindi speaker, I want to play in my native language so that I understand concepts better | Complete Hindi translation of UI, tooltips, event cards | 8 |
| ACC-02 | As a user with low bandwidth, I want offline mode so that I can play without internet | IndexedDB stores full game state, syncs when connection restored | 5 |
| ACC-03 | As a visually impaired user, I want screen reader support so that I can access the game | ARIA labels on all interactive elements, keyboard navigation | 5 |
| ACC-04 | As a colorblind user, I want non-color indicators so that I can distinguish status | Icons + text alongside colors, patterns for charts | 3 |
| ACC-05 | As a student, I want adjustable difficulty so that I can learn at my own pace | Easy/Medium/Hard modes affecting event frequency, starting capital | 5 |

### Localization Strategy
- i18next library for React
- JSON-based translation files
- Community contribution workflow for regional languages
- Cultural adaptation (not just literal translation)

### Deliverables
- [ ] Full Hindi language pack
- [ ] Offline-first architecture
- [ ] WCAG 2.1 AA compliance
- [ ] Difficulty settings

---

## Sprint 8: Beta Testing & Balance Tuning (Weeks 17-18)
**Goal:** Test with real students and refine game balance

### Activities
- **Beta Test Cohort:** 50 students across 3 universities (IIT Delhi, Pune University, Chennai Tech)
- **Test Duration:** 2 weeks
- **Data Collection:**
  - Session duration and completion rates
  - Common failure points
  - Pre/post-test learning assessment
  - Qualitative feedback surveys

### Balance Adjustments Expected
- Tweak BPA costs based on ROI complaints
- Adjust event probabilities if too punishing
- Refine tutorial based on confusion points
- Optimize performance for low-end devices

### User Stories
| ID | Story | Acceptance Criteria | Points |
|----|-------|---------------------|--------|
| TEST-01 | As a beta tester, I want to report bugs easily so that issues get fixed | In-app bug reporter with screenshot capture | 3 |
| TEST-02 | As a beta tester, I want to give feedback on difficulty so that game gets balanced | Post-session survey with Likert scale questions | 3 |
| TEST-03 | As a developer, I want analytics on player behavior so that I identify pain points | Heatmaps of clicks, funnel analysis of drop-off points | 5 |
| TEST-04 | As a developer, I want to A/B test balance changes so that I optimize gameplay | Feature flags for different economy configurations | 5 |

### Deliverables
- [ ] Beta test report with recommendations
- [ ] Balanced game economy v2.0
- [ ] Performance optimizations
- [ ] Bug fix list prioritized

---

## Sprint 9: Launch Preparation (Weeks 19-20)
**Goal:** Final polish, documentation, and deployment

### User Stories
| ID | Story | Acceptance Criteria | Points |
|----|-------|---------------------|--------|
| LAUNCH-01 | As an instructor, I want a teacher's guide so that I know how to integrate this into my course | 20-page PDF with lesson plans, discussion questions, grading rubric | 5 |
| LAUNCH-02 | As a student, I want a tutorial mode so that I learn the basics before playing | Interactive 5-minute tutorial covering Ops/BPA/MPA basics | 8 |
| LAUNCH-03 | As a user, I want fast load times so that I don't lose interest | Lighthouse score >90, initial load <3s on 3G | 5 |
| LAUNCH-04 | As a developer, I want error monitoring so that I can fix production issues quickly | Sentry integration, alerting on critical errors | 3 |
| LAUNCH-05 | As a marketer, I want a landing page so that I can promote the game | Public website with demo video, sign-up form, testimonials | 5 |

### Launch Checklist
- [ ] All critical bugs resolved
- [ ] Security audit completed
- [ ] Load testing passed (1000 concurrent users)
- [ ] Instructor guide published
- [ ] Tutorial videos recorded
- [ ] Social media campaign ready
- [ ] Support email monitored

### Deliverables
- [ ] Production deployment on Vercel
- [ ] Instructor toolkit (guide, slides, rubrics)
- [ ] Student tutorial system
- [ ] Marketing website
- [ ] Support infrastructure

---

## Burndown Chart Template

```
Sprint 0: ██████████ (24 points planned)
Sprint 1: ██████████ (26 points planned)
Sprint 2: ██████████ (26 points planned)
Sprint 3: ██████████ (26 points planned)
Sprint 4: ██████████ (24 points planned)
Sprint 5: ██████████ (26 points planned)
Sprint 6: ██████████ (26 points planned)
Sprint 7: ██████████ (26 points planned)
Sprint 8: ██████████ (16 points planned + bug fixes)
Sprint 9: ██████████ (26 points planned)
```

---

## Definition of Done (All Sprints)

✅ Code reviewed and merged  
✅ Unit tests written and passing (>80% coverage)  
✅ Integration tests passing  
✅ UX reviewed by designer  
✅ Deployed to staging environment  
✅ No critical or high-priority bugs  
✅ Documentation updated  
✅ Stakeholder demo completed  

---

## Risk Register

| Risk | Probability | Impact | Mitigation |
|------|-------------|--------|------------|
| Scope creep | High | High | Strict MVP definition, backlog grooming every sprint |
| Team capacity issues | Medium | High | Cross-train team members, maintain buffer capacity |
| Math model inaccuracies | Medium | High | Early SME validation, iterative playtesting |
| Low student engagement | Low | High | Gamification elements, leaderboard, certificates |
| Technical debt accumulation | High | Medium | Dedicate 20% of each sprint to refactoring |

---

**Document Version:** 1.0  
**Last Updated:** December 2024  
**Next Review:** After Sprint 0 completion
