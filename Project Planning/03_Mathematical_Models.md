# Mathematical Models & Game Economy
## Smart Factory Simulator - Core Formulas and Balance

---

## 1. Operations Engine Mathematics

### 1.1 Throughput Calculation
```typescript
// The bottleneck determines total factory throughput
function calculateThroughput(machines: Machine[]): number {
  const machineOutputs = machines.map(m => 
    m.currentSpeed * m.oee * (m.queue > 0 ? 1 : 0)
  );
  return Math.min(...machineOutputs);
}
```

**Key Concept:** The slowest machine limits the entire system (Theory of Constraints)

### 1.2 OEE (Overall Equipment Effectiveness)
```typescript
interface OEEComponents {
  availability: number; // Uptime / Scheduled Time
  performance: number;  // Actual Speed / Ideal Speed
  quality: number;      // Good Units / Total Units
}

function calculateOEE(components: OEEComponents): number {
  return components.availability * components.performance * components.quality;
}

// Example values
// Availability: 0.90 (90% uptime, 10% downtime)
// Performance: 0.95 (running at 95% of ideal speed)
// Quality: 0.98 (98% good units, 2% defects)
// OEE = 0.90 × 0.95 × 0.98 = 0.837 (83.7% - World class is 85%+)
```

### 1.3 Queue Dynamics (Little's Law)
```typescript
// L = λ × W
// Where:
// L = Average number of items in the system (Work in Progress)
// λ = Arrival rate (units per hour)
// W = Average time in system (hours)

function updateQueue(machine: Machine, deltaTime: number): void {
  const inputRate = machine.inputRate; // units/hour
  const outputRate = machine.currentSpeed * machine.oee; // units/hour
  
  // Queue changes based on inflow vs outflow
  machine.queue += (inputRate - outputRate) * deltaTime;
  
  // Prevent negative queue
  machine.queue = Math.max(0, machine.queue);
  
  // Detect bottleneck
  machine.isBottleneck = machine.queue > (machine.capacity * 1.5);
}
```

### 1.4 Takt Time Calculation
```typescript
// Takt Time = Available Production Time / Customer Demand
function calculateTaktTime(availableMinutes: number, customerDemand: number): number {
  return availableMinutes / customerDemand;
}

// Example:
// Available time: 480 minutes (8-hour shift)
// Customer demand: 240 units/day
// Takt Time = 480 / 240 = 2 minutes/unit
// Factory must produce one unit every 2 minutes to meet demand
```

### 1.5 Inventory Management
```typescript
interface InventoryCosts {
  holdingCost: number;      // Cost per unit per month (storage, insurance)
  stockoutPenalty: number;  // Lost revenue + goodwill per stockout event
  orderingCost: number;     // Fixed cost per order
}

function calculateTotalInventoryCost(
  unitsHeld: number,
  stockoutEvents: number,
  ordersPlaced: number,
  costs: InventoryCosts
): number {
  return (
    (unitsHeld * costs.holdingCost) +
    (stockoutEvents * costs.stockoutPenalty) +
    (ordersPlaced * costs.orderingCost)
  );
}

// Economic Order Quantity (EOQ) for optimal ordering
function calculateEOQ(
  annualDemand: number,
  orderingCost: number,
  holdingCostPerUnit: number
): number {
  return Math.sqrt((2 * annualDemand * orderingCost) / holdingCostPerUnit);
}
```

---

## 2. BPA (Business Process Automation) Mathematics

### 2.1 ROI Calculation for Automation
```typescript
interface BPAROI {
  initialInvestment: number;
  monthlySavings: number;
  maintenanceCost: number;
  expectedLifespan: number; // months
}

function calculateROIMetrics(bpa: BPAROI): {
  paybackPeriod: number;
  npv: number;
  roi: number;
} {
  const netMonthlySavings = bpa.monthlySavings - bpa.maintenanceCost;
  
  // Payback Period (months)
  const paybackPeriod = bpa.initialInvestment / netMonthlySavings;
  
  // Net Present Value (assuming 12% annual discount rate = 1% monthly)
  const discountRate = 0.01;
  let npv = -bpa.initialInvestment;
  for (let month = 1; month <= bpa.expectedLifespan; month++) {
    npv += netMonthlySavings / Math.pow(1 + discountRate, month);
  }
  
  // ROI (%)
  const totalReturns = netMonthlySavings * bpa.expectedLifespan;
  const roi = ((totalReturns - bpa.initialInvestment) / bpa.initialInvestment) * 100;
  
  return { paybackPeriod, npv, roi };
}
```

### 2.2 Automation Impact on Cycle Time
```typescript
// New Cycle Time = Old Cycle Time × (1 - Efficiency Gain) + Latency Overhead
function calculateNewCycleTime(
  oldCycleTime: number,
  automationEfficiency: number, // 0.0 to 1.0 (e.g., 0.7 = 70% reduction)
  latencyOverhead: number       // Additional time for tech complexity
): number {
  return oldCycleTime * (1 - automationEfficiency) + latencyOverhead;
}

// Example: WhatsApp Bot
// Old cycle time: 10 minutes per order
// Automation efficiency: 0.5 (50% faster)
// Latency overhead: 0.5 minutes (system processing)
// New cycle time = 10 × (1 - 0.5) + 0.5 = 5.5 minutes
```

### 2.3 Technical Debt Accumulation
```typescript
interface TechnicalDebtConfig {
  baseAccumulationRate: number;  // Debt points per month
  jugaadMultiplier: number;      // Multiplier for quick-fix solutions
  repaymentRate: number;         // Debt reduction from systematic BPA
  crashThreshold: number;        // Debt level where crashes start occurring
}

function updateTechnicalDebt(
  currentDebt: number,
  jugaadSolutions: number,
  systematicBPA: number,
  config: TechnicalDebtConfig
): number {
  const accumulation = config.baseAccumulationRate + 
                       (jugaadSolutions * config.jugaadMultiplier);
  const repayment = systematicBPA * config.repaymentRate;
  
  let newDebt = currentDebt + accumulation - repayment;
  return Math.max(0, newDebt);
}

function calculateCrashProbability(debt: number, threshold: number): number {
  if (debt < threshold * 0.5) return 0.01; // 1% base rate
  if (debt < threshold) return 0.05;        // 5% moderate risk
  if (debt < threshold * 1.5) return 0.15;  // 15% high risk
  return 0.30;                               // 30% critical risk
}
```

### 2.4 Bottleneck Detection Algorithm
```typescript
function identifyBottleneck(machines: Machine[]): Machine | null {
  if (machines.length === 0) return null;
  
  // Find machine with lowest effective throughput
  const bottleneck = machines.reduce((slowest, current) => {
    const currentThroughput = current.currentSpeed * current.oee;
    const slowestThroughput = slowest.currentSpeed * slowest.oee;
    
    // Also consider queue buildup
    const currentPressure = currentThroughput - (current.queue / current.capacity);
    const slowestPressure = slowestThroughput - (slowest.queue / slowest.capacity);
    
    return currentPressure < slowestPressure ? current : slowest;
  });
  
  // Only flag as bottleneck if significantly slower or queue overflowing
  const avgThroughput = machines.reduce((sum, m) => 
    sum + (m.currentSpeed * m.oee), 0) / machines.length;
  
  if (bottleneck.currentSpeed * bottleneck.oee < avgThroughput * 0.8 ||
      bottleneck.queue > bottleneck.capacity * 1.5) {
    return bottleneck;
  }
  
  return null; // No significant bottleneck
}
```

---

## 3. MPA (Major Projects Analysis) Mathematics

### 3.1 Monte Carlo Risk Simulation
```typescript
interface ProjectRisk {
  baseSuccessRate: number;     // 0.0 to 1.0
  complexity: number;          // 1-10 scale
  teamSkillLevel: number;      // 1-10 scale
  contingencyFund: number;     // Rupees allocated
  totalProjectCost: number;    // Rupees
}

function simulateProjectOutcome(risk: ProjectRisk): {
  success: boolean;
  actualDuration: number;
  actualCost: number;
} {
  // Calculate success probability
  const complexityPenalty = (risk.complexity / 10) * 0.3; // Max 30% penalty
  const skillBonus = (risk.teamSkillLevel / 10) * 0.2;    // Max 20% bonus
  const contingencyBonus = (risk.contingencyFund / risk.totalProjectCost) * 0.5; // Max 50% bonus
  
  const successProbability = Math.max(0.1, Math.min(0.95,
    risk.baseSuccessRate - complexityPenalty + skillBonus + contingencyBonus
  ));
  
  // Roll for success
  const success = Math.random() < successProbability;
  
  // Calculate duration variance (±40%)
  const durationVariance = success ? 
    1 + (Math.random() - 0.5) * 0.4 :   // Success: small variance
    1.5 + Math.random() * 0.5;           // Failure: 50-100% overrun
  
  // Calculate cost variance
  const costVariance = success ?
    1 + (Math.random() - 0.5) * 0.3 :    // Success: ±15%
    1.4 + Math.random() * 0.4;           // Failure: 40-80% overrun
  
  return {
    success,
    actualDuration: durationVariance,
    actualCost: costVariance
  };
}
```

### 3.2 S-Curve Cash Flow Model
```typescript
interface SCurveParams {
  totalBudget: number;
  durationMonths: number;
  curveShape: 'front-loaded' | 'linear' | 'back-loaded';
}

function calculateMonthlyBurnRate(params: SCurveParams): number[] {
  const monthlyBurns: number[] = [];
  
  for (let month = 1; month <= params.durationMonths; month++) {
    const progress = month / params.durationMonths;
    let spendProgress: number;
    
    switch (params.curveShape) {
      case 'front-loaded':
        // Spend more early (training, setup)
        spendProgress = Math.pow(progress, 0.7);
        break;
      case 'back-loaded':
        // Spend more late (equipment installation, commissioning)
        spendProgress = Math.pow(progress, 1.5);
        break;
      default: // linear
        spendProgress = progress;
    }
    
    // Calculate cumulative spend and monthly burn
    const cumulativeSpend = spendProgress * params.totalBudget;
    const prevCumulative = month === 1 ? 0 : 
      monthlyBurns.reduce((a, b) => a + b, 0);
    
    monthlyBurns.push(cumulativeSpend - prevCumulative);
  }
  
  return monthlyBurns;
}

// Example: ₹10M project, 6 months, back-loaded
// Month 1: ₹0.5M, Month 2: ₹1M, Month 3: ₹2M, Month 4: ₹2.5M, Month 5: ₹2.5M, Month 6: ₹1.5M
```

### 3.3 NPV (Net Present Value) Calculation
```typescript
interface CashFlow {
  year: number;
  cashIn: number;
  cashOut: number;
}

function calculateNPV(
  initialInvestment: number,
  cashFlows: CashFlow[],
  discountRate: number // Annual rate (e.g., 0.12 for 12%)
): number {
  let npv = -initialInvestment;
  
  cashFlows.forEach(flow => {
    const netCashFlow = flow.cashIn - flow.cashOut;
    const presentValue = netCashFlow / Math.pow(1 + discountRate, flow.year);
    npv += presentValue;
  });
  
  return npv;
}

function calculateIRR(initialInvestment: number, cashFlows: number[]): number {
  // Simplified IRR using trial and error (Newton-Raphson would be better)
  let rate = 0.1; // Start with 10%
  const tolerance = 0.0001;
  const maxIterations = 100;
  
  for (let i = 0; i < maxIterations; i++) {
    let npv = -initialInvestment;
    let derivative = 0;
    
    cashFlows.forEach((flow, year) => {
      const t = year + 1;
      npv += flow / Math.pow(1 + rate, t);
      derivative -= t * flow / Math.pow(1 + rate, t + 1);
    });
    
    if (Math.abs(npv) < tolerance) break;
    
    rate = rate - npv / derivative;
  }
  
  return rate;
}
```

### 3.4 PLI (Production Linked Incentive) Calculation
```typescript
interface PLIScheme {
  thresholdVolume: number;      // Minimum units to qualify
  minTechInvestment: number;    // Minimum automation investment
  incentiveRate: number;        // Percentage of revenue (0.04 to 0.06)
  incrementalSalesOnly: boolean; // Only on growth vs baseline
}

function calculatePLIIncentive(
  productionVolume: number,
  revenue: number,
  techInvestment: number,
  baselineRevenue: number,
  scheme: PLIScheme
): number {
  // Check eligibility
  if (productionVolume < scheme.thresholdVolume) return 0;
  if (techInvestment < scheme.minTechInvestment) return 0;
  
  // Calculate eligible revenue
  const eligibleRevenue = scheme.incrementalSalesOnly ?
    Math.max(0, revenue - baselineRevenue) : revenue;
  
  // Apply incentive rate
  return eligibleRevenue * scheme.incentiveRate;
}

// Example:
// Threshold: 100,000 units/year
// Min investment: ₹5M
// Incentive: 5% of incremental sales
// Result: If producing 120k units with ₹6M tech investment,
//         and incremental revenue is ₹50M, incentive = ₹2.5M
```

---

## 4. Random Events System

### 4.1 Event Probability and Impact
```typescript
interface GameEvent {
  id: string;
  name: string;
  baseProbability: number;    // 0.0 to 1.0
  impacts: {
    production?: number;      // Multiplier (e.g., 0.7 = 30% reduction)
    cost?: number;            // Additional cost in rupees
    duration?: number;        // Number of turns effect lasts
  };
  mitigations: Array<{
    requires: string;         // BPA/MPA upgrade ID
    reduction: number;        // Impact reduction (0.5 = 50% less)
  }>;
}

function resolveEvent(
  event: GameEvent,
  activeUpgrades: string[],
  gameState: GameState
): EventOutcome {
  // Check if event triggers
  const triggered = Math.random() < event.baseProbability;
  
  if (!triggered) {
    return { triggered: false };
  }
  
  // Calculate mitigated impact
  let productionImpact = event.impacts.production ?? 1.0;
  let costImpact = event.impacts.cost ?? 0;
  
  event.mitigations.forEach(mitigation => {
    if (activeUpgrades.includes(mitigation.requires)) {
      if (event.impacts.production) {
        const reduction = (1 - productionImpact) * mitigation.reduction;
        productionImpact += reduction;
      }
      if (event.impacts.cost) {
        costImpact *= (1 - mitigation.reduction);
      }
    }
  });
  
  return {
    triggered: true,
    productionMultiplier: productionImpact,
    additionalCost: costImpact,
    duration: event.impacts.duration ?? 1
  };
}
```

### 4.2 Event Pool Management
```typescript
const indianContextEvents: GameEvent[] = [
  {
    id: 'monsoon_delay',
    name: 'Monsoon Delay at Mumbai Port',
    baseProbability: 0.15,
    impacts: { production: 0.7, cost: 50000, duration: 1 },
    mitigations: [
      { requires: 'gps_tracking_bpa', reduction: 0.5 },
      { requires: 'backup_supplier_mpa', reduction: 0.8 }
    ]
  },
  {
    id: 'power_cut',
    name: 'Power Grid Instability',
    baseProbability: 0.20,
    impacts: { production: 0.6, cost: 30000, duration: 1 },
    mitigations: [
      { requires: 'backup_generator_mpa', reduction: 1.0 } // Complete prevention
    ]
  },
  {
    id: 'gst_audit',
    name: 'GST Compliance Audit',
    baseProbability: 0.10,
    impacts: { cost: 100000 }, // Fine if not automated
    mitigations: [
      { requires: 'gst_automator_bpa', reduction: 1.0 } // Complete prevention
    ]
  },
  {
    id: 'engineer_quits',
    name: 'Key Engineer Resigns',
    baseProbability: 0.08,
    impacts: { duration: 2 }, // Delays MPA projects by 2 turns
    mitigations: [
      { requires: 'skill_india_mpa', reduction: 0.5 }
    ]
  },
  {
    id: 'viral_demand',
    name: 'Viral Social Media Post',
    baseProbability: 0.05,
    impacts: { production: 2.0 }, // Demand doubles (can be good or bad!)
    mitigations: [] // No mitigation, need capacity planning
  }
];
```

---

## 5. Scoring & Assessment Algorithms

### 5.1 Composite Score Calculation
```typescript
interface ScoreCard {
  efficiencyScore: number;    // 0-100 (BPA focus)
  strategicScore: number;     // 0-100 (MPA focus)
  operationalScore: number;   // 0-100 (Ops focus)
  sustainabilityScore: number; // 0-100 (ESG focus)
  overallScore: number;
}

function calculateFinalScore(finalState: GameState): ScoreCard {
  // Efficiency Score (BPA)
  const efficiencyScore = Math.min(100,
    (finalState.activeBPA.length / 8) * 40 +                    // Upgrades purchased
    (finalState.automationROI > 1.5 ? 30 : finalState.automationROI * 20) + // ROI achieved
    (finalState.technicalDebt < 50 ? 30 : Math.max(0, 30 - finalState.technicalDebt / 10)) // Low debt
  );
  
  // Strategic Score (MPA)
  const strategicScore = Math.min(100,
    (finalState.completedProjects / 6) * 40 +                   // Projects completed
    (finalState.averageNPV > 0 ? 30 : 0) +                      // Positive NPV
    (finalState.projectSuccessRate > 0.8 ? 30 : finalState.projectSuccessRate * 37.5) // Success rate
  );
  
  // Operational Score (Ops)
  const operationalScore = Math.min(100,
    (finalState.averageOEE / 0.85) * 40 +                       // OEE vs world-class
    (finalState.defectRate < 0.05 ? 30 : Math.max(0, 30 - finalState.defectRate * 100)) + // Low defects
    (finalState.onTimeDelivery > 0.95 ? 30 : finalState.onTimeDelivery * 31.5) // Delivery performance
  );
  
  // Sustainability Score
  const sustainabilityScore = Math.min(100,
    (finalState.energyEfficiency / 1.2) * 30 +                  // Energy use vs baseline
    (finalState.employeeRetention > 0.9 ? 30 : finalState.employeeRetention * 33.3) + // Retention
    (finalState.complianceScore / 100) * 40                     // Regulatory compliance
  );
  
  // Weighted Overall Score
  const overallScore = 
    efficiencyScore * 0.30 +
    strategicScore * 0.30 +
    operationalScore * 0.25 +
    sustainabilityScore * 0.15;
  
  return {
    efficiencyScore: Math.round(efficiencyScore),
    strategicScore: Math.round(strategicScore),
    operationalScore: Math.round(operationalScore),
    sustainabilityScore: Math.round(sustainabilityScore),
    overallScore: Math.round(overallScore)
  };
}
```

### 5.2 Personalized Feedback Generation
```typescript
function generateFeedback(scorecard: ScoreCard, gameplayData: GameplayData): string[] {
  const feedback: string[] = [];
  
  // BPA Feedback
  if (scorecard.efficiencyScore < 60) {
    if (gameplayData.automatedNonBottlenecks) {
      feedback.push("You automated non-bottleneck stations first, wasting capital. Remember: automate the constraint!");
    }
    if (gameplayData.highTechnicalDebt) {
      feedback.push("Excessive reliance on 'jugaad' solutions led to system instability. Invest in systematic BPA.");
    }
  } else if (scorecard.efficiencyScore > 85) {
    feedback.push("Excellent automation strategy! You identified bottlenecks and achieved strong ROI.");
  }
  
  // MPA Feedback
  if (gameplayData.failedProjects > 2) {
    feedback.push("Multiple project failures suggest inadequate risk assessment. Allocate contingency funds next time.");
  }
  if (gameplayData.pliIncentiveEarned > 1000000) {
    feedback.push(`Outstanding PLI optimization: earned ₹${(gameplayData.pliIncentiveEarned / 100000).toFixed(1)} lakhs in government incentives!`);
  }
  
  // Operations Feedback
  if (gameplayData.averageOEE < 0.65) {
    feedback.push("Low OEE indicates poor maintenance or unbalanced lines. Focus on availability and quality.");
  }
  if (gameplayData.monsoonLosses > 200000) {
    feedback.push(`Monsoon delays cost you ₹${(gameplayData.monsoonLosses / 100000).toFixed(1)} lakhs. Consider logistics BPA investments.`);
  }
  
  return feedback;
}
```

---

## 6. Game Balance Constants

### 6.1 Starting Conditions (Level 1)
```typescript
const LEVEL_1_START = {
  cash: 2000000,              // ₹20 lakhs
  machines: 3,
  workers: 8,
  baseDemand: 500,            // units/month
  startingOEE: 0.65,          // 65% (room for improvement)
  defectRate: 0.08            // 8% (high, needs BPA)
};
```

### 6.2 Price Lists
```typescript
const BPA_PRICES = {
  whatsapp_bot: 50000,
  gst_automator: 75000,
  rpa_scanner: 150000,
  solar_grid: 300000,
  iot_sensors: 250000,
  ai_vision: 500000,
  erp_integration: 800000,
  predictive_maintenance: 600000
};

const MPA_COSTS = {
  backup_generator: 1500000,
  warehouse_expansion: 20000000,
  robotic_line: 150000000,
  gati_shakti: 50000000,
  skill_india: 30000000,
  dholera_unit: 500000000
};
```

### 6.3 Economic Parameters
```typescript
const ECONOMY = {
  laborCostPerWorker: 25000,      // ₹25k/month
  rawMaterialCostPerUnit: 150,    // ₹150/unit
  sellingPricePerUnit: 350,       // ₹350/unit
  electricityCostPerMonth: 50000, // ₹50k/month
  rentPerMonth: 75000,            // ₹75k/month
  loanInterestRate: 0.01,         // 1% monthly (12% annual)
  inflationRate: 0.005            // 0.5% monthly (6% annual)
};
```

---

**Document Version:** 1.0  
**Last Updated:** December 2024  
**Review Frequency:** After each playtest iteration
