# Excel Mathematical Prototype Specification
## Smart Factory: Make in India Simulator

This document defines the exact formulas and logic that must be implemented in an Excel prototype **before** coding begins. 
The Excel file serves as the "source of truth" for game balance.

---

## 1. Workbook Structure
Create an Excel file with the following sheets:
1.  **Dashboard** (Player View)
2.  **Operations_Engine** (Production Logic)
3.  **BPA_Logic** (Automation Calculations)
4.  **MPA_Finance** (Project & Cash Flow)
5.  **Events_RNG** (Random Number Generation)
6.  **Data_Dictionary** (Constants & Config)

---

## 2. Sheet Definitions & Formulas

### Sheet 1: Dashboard (Summary View)
*Inputs from other sheets to show current state.*

| Cell | Label | Formula Source | Notes |
| :--- | :--- | :--- | :--- |
| B2 | Current Month | `=Operations_Engine!B1` | Incremented by "Next Turn" button |
| B3 | Cash Balance | `=MPA_Finance!B10` | Updated every turn |
| B4 | OEE Score | `=Operations_Engine!H5` | % Value |
| B5 | Total Orders | `=Operations_Engine!C10` | Pending + Completed |
| B6 | Net Profit (MTD) | `=MPA_Finance!B15` | Revenue - Costs |

---

### Sheet 2: Operations_Engine (Core Physics)
*Calculates production flow, bottlenecks, and Takt Time.*

#### A. Configuration (Top Rows)
- **B1:** `Month` (Manual Input: 1, 2, 3...)
- **B2:** `Target Demand` (e.g., 1000 units)
- **B3:** `Working Hours/Month` (Constant: 160 hours)
- **B4:** `Takt Time Target` = `(B3 * 3600) / B2` (Seconds per unit)

#### B. Station Logic (Rows 10-20)
*Simulate 4 stations: Cutting, Assembly, Testing, Packing.*

| Col | Header | Formula/Logic |
| :--- | :--- | :--- |
| A | Station Name | Text (e.g., "Assembly") |
| B | Base Cycle Time | Input (e.g., 45 sec) |
| C | BPA Modifier | `=IF(BPA_Logic!Station_Active="Yes", 0.7, 1.0)` |
| D | Effective Cycle Time | `=B2 * C2` |
| E | Workers Assigned | Input (e.g., 2) |
| F | Station Capacity/hr | `=(3600 / D2) * E2` |
| G | Queue Size | `=MAX(0, Previous_Queue + Input_Rate - Output_Rate)` |
| H | Is Bottleneck? | `=IF(D2=MAX($D$10:$D$13), "YES", "NO")` |

#### C. OEE Calculation (Bottom Section)
- **Availability:** `= (Operating Time - Downtime) / Operating Time`
- **Performance:** `= (Total Units Produced * Ideal Cycle Time) / Operating Time`
- **Quality:** `= (Good Units) / (Total Units Produced)`
- **OEE Score:** `= Availability * Performance * Quality`

---

### Sheet 3: BPA_Logic (Automation Impact)
*Calculates cost savings vs. implementation costs.*

#### A. Upgrade Table
| Col | Header | Example Data |
| :--- | :--- | :--- |
| A | Upgrade Name | "GST Automator" |
| B | Cost (One-time) | ₹50,000 |
| C | Cost (Monthly) | ₹5,000 |
| D | Efficiency Gain | 0.9 (90% reduction in manual time) |
| E | Risk Factor | 0.05 (5% chance of failure) |
| F | Status | Dropdown: "None", "Jugaad", "Pro" |

#### B. Calculation Logic
- **If "Jugaad":** 
  - Cost = `Base_Cost * 0.4`
  - Efficiency = `Base_Gain * 0.6`
  - Risk = `Base_Risk * 3.0`
- **If "Pro":**
  - Cost = `Base_Cost`
  - Efficiency = `Base_Gain`
  - Risk = `Base_Risk`

- **Monthly Savings:** `= (Manual_Labor_Hours * Hourly_Rate * Efficiency_Gain) - Monthly_Cost`
- **ROI Months:** `= One_Time_Cost / Monthly_Savings`

---

### Sheet 4: MPA_Finance (Cash Flow & Projects)
*Handles capital expenditure, loans, and PLI incentives.*

#### A. Cash Flow Statement
| Row | Label | Formula |
| :--- | :--- | :--- |
| 1 | Opening Balance | `=Previous_Month_Closing` |
| 2 | (+) Revenue | `=Units_Sold * Selling_Price` |
| 3 | (-) Material Cost | `=Units_Produced * Material_Cost_Per_Unit` |
| 4 | (-) Labor Cost | `=Total_Workers * Salary` |
| 5 | (-) BPA OpEx | `=SUM(BPA_Logic!Monthly_Costs)` |
| 6 | (-) MPA CapEx | `=SUM(Active_Projects_Burn_Rate)` |
| 7 | (+) PLI Incentive | `=IF(Conditions_Met, Revenue * 0.04, 0)` |
| 8 | (-) Penalties/Fines | `=IF(Compliance<Threshold, Random_Fine, 0)` |
| 9 | Net Cash Flow | `=Sum(2:8)` |
| 10 | Closing Balance | `=B1 + B9` |

#### B. Project S-Curve Logic
- **Month 1-3:** Burn Rate = `Total_Budget * 0.1`
- **Month 4-6:** Burn Rate = `Total_Budget * 0.3`
- **Month 7+:** Burn Rate = `Total_Budget * 0.2` until completion.
- **Completion Check:** `=IF(SUM(Spent)>=Budget, "Complete", "In Progress")`

---

### Sheet 5: Events_RNG (Randomness)
*Simulates Indian market volatility.*

#### A. Probability Table
| Event ID | Event Name | Probability | Impact Type | Impact Value |
| :--- | :--- | :--- | :--- | :--- |
| 1 | Monsoon Delay | 15% | Logistics | +2 Days Lead Time |
| 2 | Power Cut | 20% | Production | -10% Capacity |
| 3 | GST Audit | 5% | Finance | ₹25,000 Fine (if non-compliant) |
| 4 | Viral Order | 2% | Demand | +200% Orders |

#### B. RNG Logic (Excel Formula)
- `=RAND()` generates a number between 0 and 1.
- **Trigger Event:** `=IF(RAND() < Probability, "Triggered", "Safe")`
- **Apply Impact:** Use `IF` statements in Operations/Finance sheets to adjust values if event is "Triggered".

---

### Sheet 6: Data_Dictionary (Constants)
*Centralized constants for easy balancing.*

| Constant | Value | Description |
| :--- | :--- | :--- |
| `Hourly_Wage` | ₹150 | Average worker wage |
| `Material_Cost` | ₹500 | Raw material per unit |
| `Selling_Price` | ₹1200 | Sale price per unit |
| `PLI_Threshold` | ₹5Cr | Min revenue for PLI |
| `Bank_Interest` | 12% | Loan interest rate |
| `Jugaad_Multiplier` | 0.4 | Cost reduction for Jugaad |

---

## 3. Validation Steps (Before Coding)
1.  **Balance Test:** Play 12 turns manually. Does the player go bankrupt too easily? Adjust `Hourly_Wage` or `Selling_Price`.
2.  **BPA ROI Test:** Buy an upgrade. Does the "Monthly Savings" formula show positive ROI within 6 months? If not, tweak `Efficiency_Gain`.
3.  **MPA Stress Test:** Start a large project. Does the "Closing Balance" drop below zero? If so, add a "Loan" mechanic.
4.  **Event Frequency:** Run 100 simulations (copy-paste rows). Do events trigger at the expected % rates?

## 4. Handoff to Developers
Once the Excel sheet is balanced:
- Export `Data_Dictionary` as `constants.json`.
- Export `Upgrade Table` as `bpa_upgrades.json`.
- Copy formulas into `src/engine/math.ts` as TypeScript functions.
