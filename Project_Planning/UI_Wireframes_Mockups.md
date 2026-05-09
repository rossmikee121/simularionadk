# UI Wireframes & Mockups Specification
## Smart Factory: Make in India Simulator

This document describes the visual layout and user flow for the web-based simulation. 
Developers should implement these using React components and Tailwind CSS.

---

## 1. Global Layout Structure
**Orientation:** Mobile-First (Responsive Desktop)
**Theme:** Clean, Industrial, Data-Dense but Readable

### A. Header (Sticky Top)
- **Left:** Game Logo ("Smart Factory Bharat") + Current Level Badge (e.g., "Level 1: Okhla Workshop")
- **Center:** Current Turn Indicator (e.g., "Month 4 / 36") with a "Next Month" button (Prominent Green).
- **Right:** Critical Resources Dashboard (Always Visible):
  - 💰 Cash: ₹2,50,000 (Red if < ₹50k)
  - 😊 Morale: 85% (Icon changes based on level)
  - ⚡ Power: Stable / Unstable (Indicator)
  - 📦 Orders Pending: 120 units

### B. Navigation Tabs (Bottom Bar on Mobile, Top Sub-nav on Desktop)
1.  **🏭 Floor (Operations)** - Default View
2.  **💻 Office (BPA)** - Automation Upgrades
3.  **🏢 Boardroom (MPA)** - Strategic Projects
4.  **📊 Reports** - KPIs & Teacher Dashboard

---

## 2. Screen Mockups

### Screen 1: The Factory Floor (Operations Tab)
*Purpose: Visualize the production line, bottlenecks, and daily management.*

**Layout:**
- **Top Section: Live KPI Ticker**
  - OEE Score: 72% (Color coded: <60% Red, 60-85% Yellow, >85% Green)
  - Takt Time: 45s (Target: 40s) ⚠️ *Flashing if behind target*
  - Defect Rate: 2.1%
  
- **Middle Section: Visual Production Line (Horizontal Scroll on Mobile)**
  - Representation of 4-5 Stations (e.g., Cutting → Assembly → Testing → Packing).
  - **Visual Logic:**
    - Each station is a card showing: Machine Name, Current Speed, Queue Size (stack of boxes icon).
    - **Bottleneck Highlight:** If Queue > Capacity, the card turns Amber/Red and shakes slightly.
    - **Interaction:** Clicking a station opens a modal: "Assign Worker?", "Repair?", "Upgrade?"
  
- **Bottom Section: Action Panel**
  - Buttons: "Hire Worker (₹15k)", "Buy Raw Material", "Emergency Repair".
  - **Event Toast:** Pop-up at bottom when random events occur (e.g., "⚠️ Monsoon Delay: Mumbai Port Closed").

### Screen 2: The Digital Office (BPA Tab)
*Purpose: Purchase and manage automation tools.*

**Layout:**
- **Top Section: Efficiency Gap Analysis**
  - Text: "You are losing ₹45,000/month on Manual Data Entry."
  - Recommendation: "Implement GST Automator to save 90% of admin time."

- **Middle Section: Tech Tree Grid**
  - Cards arranged in a dependency tree (Locked items are greyed out).
  - **Card Design:**
    - Icon (e.g., Robot Arm, WhatsApp Logo, Solar Panel).
    - Title: "WhatsApp Order Bot".
    - Cost: ₹50,000 (One-time) + ₹5,000/mo.
    - Benefit: "+50% Order Speed, -10% Error Rate".
    - **Toggle:** "Jugaad Mode" vs "Pro Mode" (Checkbox).
      - *Jugaad:* Cheaper, higher risk of failure.
      - *Pro:* Expensive, stable.

- **Bottom Section: Active Automations**
  - List of currently running bots with status toggles (On/Off).
  - Log: "Bot #4 failed at 14:00 due to power cut."

### Screen 3: The Boardroom (MPA Tab)
*Purpose: Manage long-term capital projects and strategy.*

**Layout:**
- **Top Section: Strategic Map**
  - Visual map of India. Pins show current factory (e.g., Pune) and potential expansion sites (e.g., Dholera, Chennai).
  
- **Middle Section: Project Pipeline (Gantt Chart View)**
  - Horizontal bars representing active projects.
  - **Project Card:**
    - Title: "PLI Scheme Compliance Upgrade".
    - Progress: 40% (Progress bar).
    - Cash Burn: ₹1.2L / month.
    - Risk Meter: 🟡 Medium (Click to mitigate).
    - **Action:** "Inject Capital", "Pause Project", "Hire Consultant".

- **Bottom Section: Government Schemes**
  - Available Grants: "Make in India Grant", "Skill India Subsidy".
  - Requirements checklist (e.g., "Must employ 50+ local workers").

### Screen 4: Reports & Debrief
*Purpose: End-of-turn analysis and final grading.*

**Layout:**
- **Charts Area:**
  - Line Graph: Cash Flow vs. Projection.
  - Bar Chart: Defect Rates over time.
  - Pie Chart: Cost Breakdown (Labor vs. Material vs. Tech).
  
- **Teacher/Student Notes:**
  - "You automated the packaging step before fixing the assembly bottleneck. Result: Inventory pile-up."
  - Score: A- (Efficiency: B, Strategy: A, Resilience: A).

---

## 3. Interaction States
- **Hover:** Show tooltips with detailed math explanations (e.g., "OEE dropped because Availability decreased by 10%").
- **Click:** Modal popups for confirmations (never navigate away from the dashboard).
- **Drag & Drop:** (Desktop only) Drag workers to machines, drag upgrades to stations.

## 4. Accessibility & Localization
- **Language Toggle:** EN/HI switch in header.
- **Font Size:** Adjustable for low-vision users.
- **Color Blind Mode:** High contrast patterns for charts (stripes/dots instead of just red/green).
