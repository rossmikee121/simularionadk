# User Stories & Acceptance Criteria
## Smart Factory Simulator - Complete Product Backlog

---

## Epic 1: Foundation & Core Architecture

### Story S0-01: Repository Setup
**As a** developer  
**I want** a React+TypeScript repository initialized with proper configuration  
**So that** we can start coding with type safety and modern tooling  

**Acceptance Criteria:**
- [ ] GitHub repo created with main branch protection
- [ ] TypeScript 5.x configured with strict mode enabled
- [ ] ESLint + Prettier configured for code consistency
- [ ] Husky pre-commit hooks set up for linting
- [ ] Basic folder structure: `/src/components`, `/src/store`, `/src/utils`, `/src/types`
- [ ] README.md with setup instructions (`npm install`, `npm run dev`)

**Technical Notes:**
```bash
npx create-react-app smart-factory --template typescript
npm install @reduxjs/toolkit react-redux
npm install -D eslint prettier husky
```

---

### Story S0-02: Redux Store Structure
**As a** developer  
**I want** Redux store slices defined for all game state domains  
**So that** state management is predictable and maintainable  

**Acceptance Criteria:**
- [ ] `gameSlice` manages month, cash, gameStatus
- [ ] `machinesSlice` manages array of machine objects
- [ ] `bpaSlice` manages active upgrades and available purchases
- [ ] `mpaSlice` manages active projects and project history
- [ ] `eventsSlice` manages event log and active effects
- [ ] Store configured with Redux DevTools integration
- [ ] Selectors created for common state queries

**State Interface:**
```typescript
interface RootState {
  game: GameState;
  machines: MachinesState;
  bpa: BPAState;
  mpa: MPAState;
  events: EventsState;
}
```

---

### Story S0-03: Mathematical Utilities
**As a** developer  
**I want** all Excel formulas ported to TypeScript utility functions  
**So that** game logic is testable and reusable  

**Acceptance Criteria:**
- [ ] `calculateThroughput()` function implemented and tested
- [ ] `calculateOEE()` function with 3 component inputs
- [ ] `updateQueue()` function following Little's Law
- [ ] `calculateROI()` returning payback, NPV, ROI percentage
- [ ] `simulateProjectOutcome()` with Monte Carlo logic
- [ ] Unit tests written for all 10 core formulas (100% pass rate)
- [ ] Test coverage report shows >90% coverage for `/utils` folder

**Test Example:**
```typescript
describe('calculateOEE', () => {
  it('should calculate correct OEE from components', () => {
    const result = calculateOEE({ availability: 0.9, performance: 0.95, quality: 0.98 });
    expect(result).toBeCloseTo(0.837, 3);
  });
});
```

---

### Story S0-04: Save/Load System
**As a** player  
**I want** to save and load my game progress  
**So that** I can play across multiple sessions  

**Acceptance Criteria:**
- [ ] IndexedDB integration using `idb` library
- [ ] Auto-save triggered after every turn (month)
- [ ] Manual save button in settings menu
- [ ] Load game option on main menu
- [ ] Save data includes: current month, all state, event history
- [ ] Tested on Chrome, Firefox, Edge
- [ ] Graceful handling if IndexedDB not available (fallback to localStorage)

**Data Structure:**
```typescript
interface SavedGame {
  version: string;
  timestamp: number;
  month: number;
  state: GameState;
  metadata: {
    playerName: string;
    playtimeMinutes: number;
  };
}
```

---

### Story S0-05: CI/CD Pipeline
**As a** developer  
**I want** automated deployment pipeline configured  
**So that** code changes are automatically deployed to staging  

**Acceptance Criteria:**
- [ ] Vercel project connected to GitHub repo
- [ ] Auto-deploy on push to main branch
- [ ] Preview deployments on pull requests
- [ ] Environment variables configured for API keys
- [ ] Build time < 3 minutes
- [ ] Deployment notifications sent to Slack/Discord

---

## Epic 2: Operations Engine

### Story OP-01: Machine Queue Visualization
**As a** player  
**I want** to see queue bars for each machine  
**So that** I can visually identify bottlenecks  

**Acceptance Criteria:**
- [ ] Each machine displays horizontal bar showing queue size
- [ ] Bar color changes: green (<50%), amber (50-80%), red (>80%)
- [ ] Tooltip shows exact queue count and capacity
- [ ] Longest queue pulses or has special highlight
- [ ] Updates smoothly every turn without flickering
- [ ] Mobile-responsive (bars don't overflow on small screens)

**Visual Design:**
```
Machine A: [████████░░] 8/10 units (amber)
Machine B: [██████████] 15/10 units (red) ← Bottleneck!
Machine C: [████░░░░░░] 4/10 units (green)
```

---

### Story OP-02: Worker Allocation
**As a** player  
**I want** to assign workers to different machines  
**So that** I can optimize throughput  

**Acceptance Criteria:**
- [ ] Drag-and-drop interface for worker assignment
- [ ] Each machine shows assigned workers count
- [ ] Throughput recalculates immediately when workers moved
- [ ] Warning if machine has 0 workers assigned
- [ ] Total workers assigned cannot exceed total workforce
- [ ] Visual indicator of optimal worker distribution (suggestion)

**Interaction Flow:**
1. Player drags worker avatar from pool to machine
2. Machine highlights on hover (valid drop target)
3. Drop triggers state update
4. Throughput numbers animate to new values
5. Toast notification: "Throughput increased by 15%"

---

### Story OP-03: OEE Dashboard
**As a** player  
**I want** to see real-time OEE calculations  
**So that** I understand machine efficiency  

**Acceptance Criteria:**
- [ ] Gauge chart showing overall factory OEE (0-100%)
- [ ] Breakdown into 3 components: Availability, Performance, Quality
- [ ] Color coding: <65% red, 65-85% amber, >85% green
- [ ] Historical trend line (last 12 months)
- [ ] Clicking gauge opens detailed modal with improvement tips
- [ ] Updates within 200ms of any state change

**Gauge Specifications:**
- Range: 0-100%
- Target marker at 85% (world-class)
- Current value displayed in large font
- Component breakdown as stacked bar below

---

### Story OP-04: Bottleneck Alerts
**As a** player  
**I want** warnings when queues overflow  
**So that** I can prevent production delays  

**Acceptance Criteria:**
- [ ] Red alert banner appears when any queue > capacity × 2
- [ ] Alert text identifies specific machine causing bottleneck
- [ ] Tooltip explains impact: "This limits total throughput to X units/hour"
- [ ] Suggestion button: "Add worker" or "Upgrade machine"
- [ ] Alert dismissible but reappears next turn if unresolved
- [ ] Sound effect optional (can be muted in settings)

**Alert Message:**
```
⚠️ Bottleneck Detected!
Machine B queue is at 150% capacity
Current impact: Limiting throughput to 45 units/hour
[Assign Worker] [View Upgrades] [Dismiss]
```

---

### Story OP-05: Inventory Management
**As a** player  
**I want** to purchase raw materials  
**So that** production doesn't stop due to stockouts  

**Acceptance Criteria:**
- [ ] Inventory panel shows current stock levels for 3 material types
- [ ] Buy/Sell buttons with quantity input
- [ ] Real-time cost calculation as quantity changes
- [ ] Warning when stock < 7 days of production
- [ ] Stockout prevents production (machine queues empty)
- [ ] EOQ (Economic Order Quantity) suggestion shown
- [ ] Bulk discount applied for orders > 1000 units

**Inventory Display:**
```
Raw Material A: 450 units (12 days remaining)
[Buy: ____ units @ ₹150/unit = ₹____] [Sell]
💡 Suggested order: 1200 units (EOQ) - saves 15%
```

---

## Epic 3: BPA System

### Story BPA-01: Upgrade Shop Interface
**As a** player  
**I want** to browse available BPA upgrades  
**So that** I can plan automation investments  

**Acceptance Criteria:**
- [ ] Grid layout showing 8 upgrade cards
- [ ] Filter by level requirement (1/2/3)
- [ ] Sort by cost, ROI, or effect type
- [ ] Each card shows: name, cost, effect description, unlock level
- [ ] Locked upgrades show grayed with requirement tooltip
- [ ] Search bar to find specific upgrades
- [ ] "Compare" feature to view 2-3 upgrades side-by-side

**Card Layout:**
```
┌─────────────────────────┐
│ 🤖 WhatsApp Business Bot │
│ Level 1 | ₹50,000       │
│                         │
│ Effect: +50% order speed│
│ ROI: 3.2 months         │
│                         │
│ [Purchase] [Details ▼]  │
└─────────────────────────┘
```

---

### Story BPA-02: Purchase Flow
**As a** player  
**I want** to purchase and activate BPA tools  
**So that** I can reduce manual work  

**Acceptance Criteria:**
- [ ] Purchase confirmation modal with summary
- [ ] Shows impact on monthly costs and savings
- [ ] Insufficient funds shows error with suggested actions
- [ ] Successful purchase triggers celebration animation
- [ ] Upgrade immediately applies effects to KPIs
- [ ] Receipt added to transaction history
- [ ] Undo window (5 seconds) for accidental purchases

**Confirmation Modal:**
```
Confirm Purchase: GST Automator

Cost: ₹75,000
Monthly Savings: ₹12,000
Payback Period: 6.3 months

This will eliminate GST compliance fines.

[Cancel] [Confirm Purchase]
```

---

### Story BPA-03: ROI Calculator
**As a** player  
**I want** to see ROI calculations before buying  
**So that** I make informed decisions  

**Acceptance Criteria:**
- [ ] ROI calculator accessible from every upgrade card
- [ ] Shows payback period in months
- [ ] Shows NPV over 3-year horizon
- [ ] Shows ROI percentage
- [ ] Interactive sliders to adjust assumptions (usage rate, maintenance)
- [ ] Comparison to factory average ROI
- [ ] Warning if ROI < threshold (12 months)

**Calculator Output:**
```
Investment Analysis: AI Quality Vision

Initial Cost: ₹5,00,000
Monthly Savings: ₹85,000
Maintenance: ₹5,000/month

→ Payback: 6.3 months
→ NPV (3 yrs): ₹24.2 lakhs
→ ROI: 187%

⚠️ Note: Assumes 80% defect reduction
```

---

### Story BPA-04: Non-Bottleneck Warning
**As a** player  
**I want** to be warned if I automate non-bottlenecks  
**So that** I don't waste money  

**Acceptance Criteria:**
- [ ] Warning modal appears when purchasing non-bottleneck automation
- [ ] Message: "This won't increase throughput - bottleneck is elsewhere"
- [ ] Identifies actual bottleneck machine
- [ ] Suggests alternative: automate bottleneck first or add capacity
- [ ] Player can override warning (purchase anyway)
- [ ] Warning logged in tutorial hints for learning

**Warning Modal:**
```
⚠️ Inefficient Automation Detected!

You're automating Machine A, but the bottleneck is Machine C.

Automating non-bottlenecks won't increase overall throughput.
You'll spend ₹1.5 lakhs with zero throughput gain.

Recommendations:
• Automate Machine C first (the actual bottleneck)
• Add a worker to Machine C
• Upgrade Machine C speed

[Override & Purchase Anyway] [Cancel & View Bottleneck]
```

---

### Story BPA-05: Technical Debt System
**As a** player  
**I want** technical debt to accumulate from jugaad solutions  
**So that** I face long-term consequences  

**Acceptance Criteria:**
- [ ] Technical debt meter visible on dashboard (0-100 scale)
- [ ] Debt increases when choosing quick-fix options
- [ ] Debt decreases when implementing systematic BPA
- [ ] Random system crashes occur when debt > 75
- [ ] Crash severity scales with debt level
- [ ] End-game report penalizes high debt
- [ ] Tutorial explains debt concept early

**Debt Meter Visual:**
```
Technical Debt: ▓▓▓▓▓▓░░░░ 62/100
Status: ⚠️ Moderate Risk
Crash Probability: 5% per month

Actions to reduce debt:
• Implement ERP Integration (-20 points)
• Replace jugaad scripts with RPA (-15 points)
```

---

## Epic 4: MPA Projects

### Story MPA-01: Project Initiation Wizard
**As a** player  
**I want** to initiate multi-month projects  
**So that** I can expand capacity  

**Acceptance Criteria:**
- [ ] Step-by-step wizard for project selection
- [ ] Shows 6 available MPA projects with details
- [ ] Each project displays: duration, cost, risk level, expected ROI
- [ ] Prerequisites checked (e.g., "Requires Level 2")
- [ ] Cash flow impact preview (monthly burn rate)
- [ ] Cannot start if insufficient cash reserves
- [ ] Multiple projects can run concurrently

**Wizard Steps:**
1. Select Project → 2. Configure Options → 3. Review Impact → 4. Confirm

---

### Story MPA-02: Gantt Chart Visualization
**As a** player  
**I want** to see Gantt charts for active projects  
**So that** I track progress  

**Acceptance Criteria:**
- [ ] Horizontal bar chart showing project timeline
- [ ] Each project row shows name, start/end dates, % complete
- [ ] Current month marked with vertical line
- [ ] Completed phases shown in green, in-progress in blue
- [ ] Delayed projects shown in red with reason tooltip
- [ ] Clicking project opens detail modal
- [ ] Zoom controls for viewing different time ranges

**Gantt Example:**
```
Project                    Month 1  2  3  4  5  6
Warehouse Expansion        [██████][██░░░░]     75%
Robotic Assembly Line             [████████████] 45%
Skill India Training       [████]                100% ✓
```

---

### Story MPA-03: Contingency Planning
**As a** player  
**I want** to allocate contingency funds  
**So that** I can mitigate project risks  

**Acceptance Criteria:**
- [ ] Slider to set contingency % (0-30% of project cost)
- [ ] Real-time display of success probability improvement
- [ ] Recommended contingency shown based on risk level
- [ ] Funds reserved from available cash
- [ ] Unused contingency returned on project completion
- [ ] Tooltip explains trade-off: higher contingency = lower risk

**Contingency Calculator:**
```
Project: Robotic Assembly Line (₹15 Cr)

Base Success Rate: 75%
Contingency: [━━━━━●━━━━━] 10% (₹1.5 Cr)

With 10% contingency:
→ Success Rate: 82% (+7%)
→ Reserved Cash: ₹1.5 Cr

Recommended: 15% for high-complexity projects
```

---

### Story MPA-04: S-Curve Cash Flow
**As a** player  
**I want** to experience S-curve cash flow  
**So that** I understand capital intensity  

**Acceptance Criteria:**
- [ ] Monthly burn rate shown in project details
- [ ] Cumulative spend graph with S-curve shape
- [ ] Cash flow forecast updated each month
- [ ] Warning if projected cash < 0 during project
- [ ] Different curve shapes for different project types
- [ ] Actual vs planned spend comparison

**Cash Flow Graph:**
```
Cumulative Spend (₹ Cr)
20 ┤                    ╭───
15 ┤               ╭────╯
10 ┤          ╭────╯
 5 ┤     ╭────╯
 0 ┼────╯
   └─┬─┬─┬─┬─┬─┬─┬─
     1 2 3 4 5 6 7 8 (months)
```

---

### Story MPA-05: Monte Carlo Outcomes
**As a** player  
**I want** realistic uncertainty in project outcomes  
**So that** I learn risk management  

**Acceptance Criteria:**
- [ ] Project completion triggers random outcome calculation
- [ ] Success/failure determined by probability formula
- [ ] Actual duration varies ±40% from plan
- [ ] Actual cost varies based on success/failure
- [ ] Post-mortem screen explains what happened
- [ ] Lessons learned added to player profile
- [ ] Can review historical project outcomes

**Post-Mortem Example:**
```
Project Complete: Warehouse Expansion

Outcome: ✅ Success (completed ahead of schedule!)

Planned: 4 months, ₹2.0 Cr
Actual: 3 months, ₹1.8 Cr

Success Factors:
• Adequate contingency (15%)
• High team skill level
• Favorable weather conditions

Lessons: Your risk management approach is excellent!
```

---

## Epic 5: Events & Crises

### Story EVT-01: Random Event Cards
**As a** player  
**I want** to receive random event cards each month  
**So that** the game feels dynamic  

**Acceptance Criteria:**
- [ ] Event card popup at start of each turn (before decisions)
- [ ] Card shows: event name, description, icon
- [ ] 20 unique events implemented with Indian context
- [ ] Probability weighted (common events appear more often)
- [ ] Card animation (slide in from top)
- [ ] Sound effect plays (optional, muteable)
- [ ] Event added to history log

**Event Card Design:**
```
┌────────────────────────────┐
│ 🌧️ Monsoon Delay           │
│                            │
│ Heavy rains have delayed   │
│ shipments at Mumbai Port.  │
│                            │
│ Raw materials: -30%        │
│ Additional cost: ₹50,000   │
│                            │
│ [Choose Response ▼]        │
└────────────────────────────┘
```

---

### Story EVT-02: Mitigation Choices
**As a** player  
**I want** to choose mitigation strategies  
**So that** I can minimize damage  

**Acceptance Criteria:**
- [ ] 2-3 response options per event
- [ ] Each option shows cost and effectiveness
- [ ] Some options require specific BPA/MPA upgrades
- [ ] Default option available if no upgrades owned
- [ ] Choice impacts immediate and future turns
- [ ] Decision logged in event history

**Choice Example:**
```
How do you respond to the monsoon delay?

Option A: Air freight emergency supplies
   Cost: ₹1,20,000
   Impact: Recover 80% of lost materials
   Time: Immediate

Option B: Wait for port to clear
   Cost: ₹0
   Impact: Recover 40% after 2 weeks
   Time: Production delayed 1 turn

Option C: Use GPS tracking (requires upgrade)
   Cost: ₹30,000
   Impact: Recover 90%, reroute shipments
   Time: Immediate

[Select Option]
```

---

### Story EVT-03: Lasting Consequences
**As a** player  
**I want** events to have lasting consequences  
**So that** decisions matter  

**Acceptance Criteria:**
- [ ] Some events create multi-turn effects
- [ ] Status badge shows active effects on dashboard
- [ ] Tooltip shows remaining duration
- [ ] Effects stack if multiple similar events occur
- [ ] Early resolution possible with additional investment
- [ ] End-of-turn summary shows all active effects

**Active Effects Display:**
```
Active This Month:
🌧️ Monsoon Aftermath (2 turns remaining)
   • Raw material costs +20%
   • Delivery times +2 days

🔧 Equipment Damage (1 turn remaining)
   • Machine B OEE -15%
```

---

### Story EVT-04: Upgrade Synergies
**As a** player  
**I want** BPA/MPA investments to reduce event impacts  
**So that** preparation is rewarded  

**Acceptance Criteria:**
- [ ] Event resolution checks for relevant upgrades
- [ ] Automatic reduction applied if upgrade owned
- [ ] Tooltip explains: "GPS Tracking reduced impact by 50%"
- [ ] Some upgrades completely prevent specific events
- [ ] Synergy bonuses for upgrade combinations
- [ ] Tutorial highlights prevention benefits

**Prevention Example:**
```
✅ GST Automator Active!

The GST compliance audit found no issues.
Fine avoided: ₹1,00,000

Your automation investment paid for itself!
```

---

### Story EVT-05: Event History Log
**As a** player  
**I want** to see an event log  
**So that** I can review what happened  

**Acceptance Criteria:**
- [ ] Scrollable list of all past events
- [ ] Each entry shows: date, event name, choice made, outcome
- [ ] Filter by event type (supply, demand, operational, financial)
- [ ] Search functionality
- [ ] Export to PDF for reports
- [ ] Timeline view option

**Log Entry:**
```
Month 8: Power Grid Instability
Choice: Used backup generator (₹0 cost)
Outcome: No production loss
Lesson: MPA investment in generator prevented ₹2L loss
```

---

## Epic 6: UI/UX Polish

### Story UI-01: KPI Trend Charts
**As a** player  
**I want** to see KPI trends over time  
**So that** I can spot patterns  

**Acceptance Criteria:**
- [ ] Line charts for: Cash Flow, OEE, Morale, Defect Rate
- [ ] 12-month rolling window by default
- [ ] Zoom to view full 36-month game
- [ ] Hover tooltips show exact values
- [ ] Compare mode: overlay two metrics
- [ ] Export chart as PNG

---

### Story UI-02: Traffic Light Indicators
**As a** player  
**I want** traffic light indicators  
**So that** I quickly understand status  

**Acceptance Criteria:**
- [ ] Red/Amber/Green icons for all critical metrics
- [ ] Thresholds configurable in settings
- [ ] Tooltips explain why metric is red/amber/green
- [ ] Dashboard summary shows count of each color
- [ ] Clicking red icon jumps to relevant section

---

### Story UI-03: Mobile Responsiveness
**As a** mobile user  
**I want** collapsible panels and touch-friendly UI  
**So that** I can play on my phone  

**Acceptance Criteria:**
- [ ] Hamburger menu for navigation
- [ ] Accordion sections for detailed views
- [ ] Touch targets minimum 44×44 pixels
- [ ] Swipe gestures between tabs
- [ ] Text readable without zooming (16px minimum)
- [ ] Tested on iPhone SE, Pixel 4, iPad

---

### Story UI-04: Tab Navigation
**As a** player  
**I want** to switch between 3 tabs  
**So that** I focus on one area at a time  

**Acceptance Criteria:**
- [ ] Tabs: Factory Floor | Automation Office | Boardroom
- [ ] Smooth transition animations
- [ ] State preserved when switching tabs
- [ ] Badge counts show pending items per tab
- [ ] Keyboard shortcuts (Ctrl+1, Ctrl+2, Ctrl+3)
- [ ] Active tab highlighted clearly

---

### Story UI-05: PDF Report Generation
**As a** player  
**I want** exportable reports  
**So that** I can share results  

**Acceptance Criteria:**
- [ ] Generate PDF with one click
- [ ] Includes: final scorecard, KPI charts, event summary
- [ ] Personalized feedback section
- [ ] Company logo placeholder
- [ ] File named: `SmartFactory_Report_StudentName_Month36.pdf`
- [ ] Download starts immediately

---

## Epic 7: Assessment System

### Story ASSESS-01: End-Game Report Card
**As a** student  
**I want** a detailed end-game report  
**So that** I understand my performance  

**Acceptance Criteria:**
- [ ] Scorecard with 4 categories (0-100 each)
- [ ] Radar chart visualization
- [ ] Class percentile ranking
- [ ] Personalized feedback messages (5-10 items)
- [ ] Comparison to optimal strategy
- [ ] Share button for social media

---

### Story ASSESS-02: Money Loss Waterfall
**As a** student  
**I want** to see where I lost money  
**So that** I learn from mistakes  

**Acceptance Criteria:**
- [ ] Waterfall chart showing cost drivers
- [ ] Categories: Labor, Materials, Downtime, Fines, Project Overruns
- [ ] Comparison to "optimal play" benchmark
- [ ] Clicking bar shows detailed breakdown
- [ ] Top 3 improvement recommendations

---

### Story ASSESS-03: Teacher Analytics
**As a** teacher  
**I want** to see class averages  
**So that** I identify common struggles  

**Acceptance Criteria:**
- [ ] Dashboard showing class performance distributions
- [ ] Heatmap of common mistakes
- [ ] Individual student progress tracking
- [ ] Anonymized data option
- [ ] Export to CSV for LMS import

---

### Story ASSESS-04: Grade Export
**As a** teacher  
**I want** to export grades  
**So that** I can integrate with LMS  

**Acceptance Criteria:**
- [ ] CSV format compatible with Moodle/Canvas
- [ ] Columns: Student Name, Overall Score, Category Scores, Completion Status
- [ ] Customizable rubric weights
- [ ] Batch export for entire class
- [ ] Includes timestamp and course ID

---

### Story ASSESS-05: Discussion Prompts
**As a** teacher  
**I want** discussion prompts generated  
**So that** I facilitate debrief sessions  

**Acceptance Criteria:**
- [ ] AI-generated questions based on class performance
- [ ] 5-10 questions per session
- [ ] Categorized by topic (BPA, MPA, Ops)
- [ ] Difficulty levels (basic, intermediate, advanced)
- [ ] Printable handout format

---

## Epic 8: Accessibility & Localization

### Story ACC-01: Hindi Translation
**As a** Hindi speaker  
**I want** to play in my native language  
**So that** I understand concepts better  

**Acceptance Criteria:**
- [ ] Complete translation of all UI text
- [ ] Translated tooltips and help content
- [ ] Translated event cards and feedback
- [ ] Language toggle in settings
- [ ] Fonts support Devanagari script
- [ ] Right-to-left layout considerations (if needed)

---

### Story ACC-02: Offline Mode
**As a** user with low bandwidth  
**I want** offline mode  
**So that** I can play without internet  

**Acceptance Criteria:**
- [ ] Full game state stored in IndexedDB
- [ ] All assets cached on first load
- [ ] Queue actions when offline, sync when online
- [ ] Clear indicator of online/offline status
- [ ] Conflict resolution if played on multiple devices

---

### Story ACC-03: Screen Reader Support
**As a** visually impaired user  
**I want** screen reader support  
**So that** I can access the game  

**Acceptance Criteria:**
- [ ] ARIA labels on all interactive elements
- [ ] Keyboard navigation throughout
- [ ] Focus indicators visible
- [ ] Skip links for repetitive content
- [ ] Tested with NVDA and JAWS

---

### Story ACC-04: Colorblind Accessibility
**As a** colorblind user  
**I want** non-color indicators  
**So that** I can distinguish status  

**Acceptance Criteria:**
- [ ] Icons alongside colors (✓ for green, ⚠️ for amber, ✗ for red)
- [ ] Patterns for charts (stripes, dots, etc.)
- [ ] Text labels not relying on color alone
- [ ] Tested with colorblind simulation tools
- [ ] Alternative high-contrast theme

---

### Story ACC-05: Difficulty Settings
**As a** student  
**I want** adjustable difficulty  
**So that** I can learn at my own pace  

**Acceptance Criteria:**
- [ ] Three modes: Easy, Medium, Hard
- [ ] Easy: More starting cash, fewer events, slower inflation
- [ ] Medium: Standard balance
- [ ] Hard: Less cash, more frequent events, tighter margins
- [ ] Can change difficulty before starting new game
- [ ] Leaderboards separate by difficulty

---

**Document Version:** 1.0  
**Last Updated:** December 2024  
**Total Stories:** 50+  
**Priority Legend:** P0 = Critical, P1 = High, P2 = Medium, P3 = Low
