# Smart Factory: BPA/MPA/Operations Simulator
## Game Design Document (GDD)

### 1. Executive Summary
**Project Name:** Smart Factory - Make in India Edition  
**Target Audience:** Indian University Students (Engineering, Business, Operations Management)  
**Platform:** Web-based (Mobile-first, Low-bandwidth optimized)  
**Languages:** English + Hindi (expandable to regional languages)  
**Core Concept:** Experience the journey from a small MSME workshop to a global manufacturing powerhouse while mastering Business Process Automation (BPA), Major Projects Analysis (MPA), and Operations Management.

---

### 2. Learning Objectives
Students will master:
- **BPA Competencies:**
  - Identify bottlenecks before automating
  - Calculate ROI on automation investments
  - Understand technical debt from "jugaad" solutions
  - Implement Industry 4.0 technologies (RPA, IoT, AI Vision)

- **MPA Competencies:**
  - Manage Triple Constraint (Time/Cost/Scope)
  - Apply S-Curve cash flow management
  - Evaluate government incentives (PLI Scheme)
  - Conduct risk analysis using Monte Carlo simulation

- **Operations Competencies:**
  - Apply Little's Law (L = λW)
  - Optimize OEE (Availability × Performance × Quality)
  - Manage inventory vs. stockout trade-offs
  - Respond to Indian-specific disruptions (monsoon, power cuts, GST audits)

---

### 3. Game World & Progression

#### 3.1 Three-Level Journey
**Level 1: The Workshop (Months 1-12)**
- Setting: Small unit in Okhla/Peenya industrial area
- Workforce: 5-10 manual laborers
- Focus: Basic operations, identifying bottlenecks
- Unlock Condition: Achieve 10% net margin for 3 consecutive months

**Level 2: The Cluster Player (Months 13-24)**
- Setting: Electronics Manufacturing Cluster (EMC)
- Workforce: 25-50 employees + basic automation
- Focus: BPA implementation, PLI scheme optimization
- Unlock Condition: Complete 2 MPA projects successfully

**Level 3: The Global Exporter (Months 25-36)**
- Setting: Special Economic Zone (SEZ) facility
- Workforce: 100+ employees, advanced robotics
- Focus: Global supply chain, large-scale MPA
- Victory: Survive 36 months with >15% net margin, <5% defect rate

---

### 4. Core Gameplay Mechanics

#### 4.1 The Core Loop (Per Turn = 1 Month)
1. **Observe Dashboard:** Review KPIs (OEE, Cash Flow, Morale, Defect Rate)
2. **Identify Issues:** Spot bottlenecks, risks, or opportunities
3. **Make Decisions:**
   - Operations: Assign workers, manage inventory, handle crises
   - BPA: Purchase automation upgrades, reduce manual tasks
   - MPA: Initiate/continue major projects, allocate capital
4. **Run Simulation:** Click "Next Month" to process calculations
5. **Review Results:** Analyze KPI changes, receive event cards
6. **Adjust Strategy:** Pivot based on outcomes

#### 4.2 Mathematical Engine (Key Formulas)
```typescript
// Throughput Calculation
throughput = Math.min(machineSpeeds) * OEE;

// OEE Calculation
OEE = availability * performance * quality;

// BPA Impact
newCycleTime = oldCycleTime * (1 - automationEfficiency) + latencyOverhead;

// MPA Risk (Monte Carlo)
successProbability = baseRate - (complexity * skillLevel) + mitigationSpend;
actualOutcome = Math.random() < successProbability ? SUCCESS : FAILURE;

// Inventory Cost
totalInventoryCost = (unitsHeld * holdingCost) + (stockouts * lostRevenuePenalty);

// PLI Incentive Trigger
if (productionVolume > threshold && highTechInvestment > minInvestment) {
  cashBack = revenue * 0.04 to 0.06;
}
```

#### 4.3 Victory & Failure Conditions
**Victory:**
- Survive 36 months
- Net Margin > 15%
- Defect Rate < 5%
- Employee Morale > 60%

**Failure States:**
- Bankruptcy (Cash < 0 for 2 consecutive months)
- Mass Resignation (Morale < 10%)
- Regulatory Shutdown (Safety Compliance < 20%)
- Excessive Technical Debt (System Crashes > 5 times)

---

### 5. Content Database

#### 5.1 BPA Upgrades (Tech Tree)
| Upgrade | Cost | Effect | Unlock Level |
|---------|------|--------|--------------|
| WhatsApp Business Bot | ₹50,000 | +50% order speed | Level 1 |
| GST Automator | ₹75,000 | -100% admin fines | Level 1 |
| RPA Invoice Scanner | ₹1,50,000 | -80% data entry errors | Level 2 |
| Solar Smart Grid | ₹3,00,000 | -20% electricity cost | Level 2 |
| IoT Vibration Sensors | ₹2,50,000 | +15% machine availability | Level 2 |
| AI Quality Vision | ₹5,00,000 | -30% customer returns | Level 3 |
| ERP Integration | ₹8,00,000 | JIT inventory, -40% holding cost | Level 3 |
| Predictive Maintenance AI | ₹6,00,000 | -90% unscheduled downtime | Level 3 |

#### 5.2 MPA Projects
| Project | Duration | Cost | ROI | Special Requirement |
|---------|----------|------|-----|---------------------|
| Backup Generator | 2 months | ₹15,00,000 | Prevents power cut losses | Level 1 |
| Warehouse Expansion | 4 months | ₹2,00,00,000 | +50% storage capacity | Level 2 |
| Robotic Assembly Line | 12 months | ₹15,00,00,000 | +200% throughput | Level 3 |
| Project Gati Shakti | 6 months | ₹5,00,00,000 | -25% logistics cost | Govt. approval needed |
| Project Skill India | 8 months | ₹3,00,00,000 | +30% worker productivity | Training partnership |
| Dholera Smart City Unit | 18 months | ₹50,00,00,000 | +300% capacity, SEZ benefits | Level 3 only |

#### 5.3 Random Events (Indian Context)
| Event | Probability | Impact | Mitigation |
|-------|-------------|--------|------------|
| Monsoon Delay at Mumbai Port | 15% | -30% raw material arrival | GPS tracking BPA (-50% impact) |
| Power Grid Instability | 20% | -40% production for 1 month | Backup generator MPA (prevents) |
| GST Compliance Audit | 10% | Fine if manual accounting | GST Automator BPA (prevents) |
| Key Engineer Quits | 8% | MPA project delayed 1 month | Skill India project (-50% risk) |
| Viral Social Media Post | 5% | +200% demand spike | Capacity buffer needed |
| Global Chip Shortage | 12% | High-tech machines at 50% | Diversified suppliers MPA |
| Union Negotiation | 15% | Strike threat, wage increase | High morale prevents |
| PLI Scheme Announcement | 10% | Unlock 4-6% cashback | Meet volume/tech criteria |

---

### 6. User Interface Design

#### 6.1 Dashboard Layout (3 Tabs)
**Tab 1: Factory Floor (Operations)**
- Visual queue bars for each machine
- Real-time OEE gauge
- Worker allocation panel
- Inventory levels with reorder alerts
- Traffic light indicators (Red/Amber/Green)

**Tab 2: Automation Office (BPA)**
- Tech tree visualization
- ROI calculator for each upgrade
- Technical debt meter
- Current automation status dashboard

**Tab 3: Boardroom (MPA)**
- Gantt chart for active projects
- Cash flow projection graph
- Risk assessment matrix
- Government incentive tracker (PLI)

#### 6.2 Mobile-First Considerations
- Collapsible panels for small screens
- Touch-friendly buttons (min 44px)
- Swipe gestures between tabs
- Offline mode with IndexedDB persistence
- Data compression for low-bandwidth areas

---

### 7. Assessment & Debrief System

#### 7.1 End-Game Report Card
**Performance Metrics:**
- Efficiency Score (BPA): Based on automation ROI, bottleneck resolution
- Strategic Growth (MPA): Project success rate, NPV achievement
- Operational Excellence (Ops): OEE average, defect rate, inventory turnover
- Sustainability Index: Energy efficiency, employee retention, compliance

**Personalized Feedback:**
- "You automated non-bottleneck stations first, wasting ₹2.5 lakhs"
- "Excellent PLI scheme optimization: earned ₹18 lakhs in incentives"
- "Monsoon delays cost you ₹4 lakhs - consider logistics BPA next time"

#### 7.2 Teacher Dashboard
- Class average scores across all metrics
- Common mistake identification
- Individual student progress tracking
- Exportable CSV/PDF reports for grading
- Discussion prompt generator based on class performance

---

### 8. Technical Architecture

#### 8.1 Technology Stack
| Component | Technology | Justification |
|-----------|------------|---------------|
| Frontend Framework | React 18 + TypeScript | Type safety for complex math, component reusability |
| State Management | Redux Toolkit | Centralized factory state across turns |
| Visualization | Recharts + D3.js | Responsive, interactive KPI charts |
| Styling | Tailwind CSS | Rapid UI development, mobile-responsive |
| Persistence | IndexedDB + Firebase | Offline play, cloud sync when online |
| Hosting | Vercel/Netlify | Free tier sufficient, global CDN for India |
| Analytics | PostHog (self-hosted) | Track student behavior without privacy concerns |

#### 8.2 Data Structures (TypeScript Interfaces)
```typescript
interface GameState {
  month: number;
  cash: number;
  workforce: Employee[];
  machines: Machine[];
  inventory: InventoryItem[];
  activeBPA: BPAUpgrade[];
  activeMPA: MPAProject[];
  kpis: KPIs;
  events: EventLog[];
}

interface Machine {
  id: string;
  name: string;
  baseSpeed: number; // units per hour
  currentSpeed: number;
  oee: number;
  queue: number;
  isBottleneck: boolean;
  bpaUpgrades: string[];
}

interface KPIs {
  oee: number;
  defectRate: number;
  morale: number;
  cashFlow: number[];
  throughput: number;
  technicalDebt: number;
}
```

---

### 9. Development Roadmap

#### Phase 1: Pre-Production (Weeks 1-4)
- [ ] Finalize mathematical models in Excel
- [ ] Create paper prototype for playtesting
- [ ] Write complete GDD (this document)
- [ ] Design UI wireframes (Figma)
- [ ] Recruit 10 beta testers from target universities

#### Phase 2: Sprint 0 - Foundation (Weeks 5-6)
- [ ] Setup React + TypeScript repo
- [ ] Configure Redux store structure
- [ ] Port Excel formulas to TypeScript utilities
- [ ] Implement basic game loop (Next Month button)
- [ ] Setup IndexedDB for save/load

#### Phase 3: Core Mechanics (Weeks 7-14)
- [ ] Sprint 1: Operations Engine (machine queues, OEE)
- [ ] Sprint 2: BPA System (upgrades, ROI calculation)
- [ ] Sprint 3: MPA Module (projects, Gantt charts)
- [ ] Sprint 4: Event System (random events, mitigations)

#### Phase 4: Polish & Assessment (Weeks 15-20)
- [ ] Sprint 5: UI/UX refinement, data visualization
- [ ] Sprint 6: Debrief system, teacher dashboard
- [ ] Sprint 7: Hindi translation, accessibility features
- [ ] Beta testing with 50 students across 3 universities
- [ ] Balance tuning based on feedback

#### Phase 5: Launch (Week 21+)
- [ ] Deploy to production hosting
- [ ] Create instructor guide and lesson plans
- [ ] Record tutorial videos
- [ ] Marketing to engineering/business colleges
- [ ] Plan DLC (new industries: Pharma, Textiles)

---

### 10. Success Metrics

**Student Engagement:**
- Average session duration > 25 minutes
- Completion rate > 70% (reach Month 36)
- Replay rate > 40% (try different strategies)

**Learning Outcomes:**
- Pre/post-test improvement > 35% on BPA/MPA concepts
- 80% of students can correctly identify bottlenecks
- 75% can calculate simple ROI on automation

**Technical Performance:**
- Load time < 3 seconds on 3G networks
- Offline functionality 100% operational
- Zero critical bugs in first 1000 plays

---

### 11. Risks & Mitigation

| Risk | Impact | Mitigation Strategy |
|------|--------|---------------------|
| Math too complex for students | High | Add tooltips, guided tutorial, difficulty slider |
| Bandwidth issues in rural areas | Medium | Aggressive asset compression, offline-first design |
| Cultural misalignment | Medium | Involve Indian faculty in design review, pilot testing |
| Scope creep | High | Strict MVP definition, defer advanced features to DLC |
| Student cheating (save scumming) | Low | Make it learning tool, not graded on outcome alone |

---

### 12. Future Enhancements (Post-Launch)
- Multiplayer mode (compete against classmates)
- VR factory tour for immersive learning
- Industry-specific editions (Pharma, Automotive, Textiles)
- Integration with LMS (Moodle, Canvas)
- Corporate training version with real company data
- Regional language expansion (Tamil, Telugu, Bengali)

---

**Document Version:** 1.0  
**Last Updated:** December 2024  
**Authors:** Project Team  
**Status:** Draft for Review
