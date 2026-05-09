# Quality Assurance & Testing Plan

## 1. Introduction

This document outlines the comprehensive quality assurance strategy for the Smart Factory BPA/MPA Simulator. Given the educational context and Indian market focus, QA must ensure not only technical correctness but also pedagogical effectiveness, cultural appropriateness, and accessibility across diverse devices and connectivity conditions.

**QA Philosophy:** "Test early, test often, test with real users." Quality is everyone's responsibility, not just the QA team's.

---

## 2. Quality Objectives

### 2.1 Technical Quality Goals

| Metric | Target | Measurement Method | Frequency |
|--------|--------|-------------------|-----------|
| **Critical Bugs (P0)** | 0 at launch | Bug tracking system | Per release |
| **High Severity Bugs (P1)** | <3 at launch | Bug tracking system | Per release |
| **Page Load Time (3G)** | <5 seconds | Lighthouse, WebPageTest | Weekly |
| **Mobile Responsiveness** | 100% pass on target devices | BrowserStack manual testing | Per sprint |
| **Offline Functionality** | All core features work offline | Manual testing with network throttling | Per sprint |
| **Cross-Browser Compatibility** | Chrome, Firefox, Safari, Edge (last 2 versions) | Automated + manual testing | Per release |
| **Code Coverage** | >80% for core logic | Jest/Coverage reports | Per PR |
| **Accessibility (WCAG 2.1)** | AA compliance | Axe, manual testing | Per release |

### 2.2 Educational Quality Goals

| Metric | Target | Measurement Method | Frequency |
|--------|--------|-------------------|-----------|
| **Learning Objective Alignment** | 100% of features map to objectives | Traceability matrix review | Per feature |
| **Student Comprehension** | >75% achieve proficiency | Pre/post assessment comparison | Beta testing |
| **Engagement Rate** | >80% complete Level 1 | Analytics dashboard | Continuous |
| **Faculty Satisfaction** | >4.0/5.0 rating | Survey feedback | Per semester |
| **Cultural Appropriateness** | 0 reported incidents | Feedback monitoring | Continuous |
| **Language Quality (Hindi)** | Native speaker approval | Expert review | Per content update |

---

## 3. Testing Levels & Strategy

### 3.1 Unit Testing

**Purpose:** Verify individual functions and components work correctly in isolation.

**Scope:**
- Mathematical engine formulas (Takt Time, OEE, PLI calculations)
- Game state management functions
- Utility functions (currency formatting, date handling)
- Redux reducers and selectors

**Tools:** Jest, React Testing Library

**Responsibility:** Developers (write during development)

**Entry Criteria:** Code complete for individual function/component

**Exit Criteria:** 
- All tests pass
- Code coverage >80% for critical paths
- No known defects

**Example Test Case:**
```typescript
describe('calculateOEE', () => {
  test('should return correct OEE with given availability, performance, quality', () => {
    const availability = 0.90;
    const performance = 0.85;
    const quality = 0.95;
    const expected = 0.72675; // 0.90 * 0.85 * 0.95
    
    expect(calculateOEE(availability, performance, quality)).toBeCloseTo(expected, 4);
  });
  
  test('should return 0 if any component is 0', () => {
    expect(calculateOEE(0, 0.85, 0.95)).toBe(0);
    expect(calculateOEE(0.90, 0, 0.95)).toBe(0);
    expect(calculateOEE(0.90, 0.85, 0)).toBe(0);
  });
});
```

---

### 3.2 Integration Testing

**Purpose:** Verify that different modules work together correctly.

**Scope:**
- Operations engine + UI components
- BPA upgrade purchase + game state updates
- MPA project progression + cash flow calculations
- Save/load functionality with IndexedDB
- Event system triggering and state modifications

**Tools:** Jest, Cypress (for E2E flows)

**Responsibility:** Developers + QA Engineer

**Entry Criteria:** All related unit tests passing

**Exit Criteria:**
- All integration tests pass
- Data flows correctly between components
- No regression in previously working integrations

**Example Test Scenario:**
```gherkin
Scenario: Player purchases BPA upgrade and sees impact
  Given player has ₹50,000 in cash
  And current defect rate is 5%
  When player purchases "AI Quality Vision" for ₹30,000
  Then cash should decrease to ₹20,000
  And defect rate should decrease to 1.5%
  And OEE quality component should increase
  And upgrade should appear in "Active Upgrades" list
```

---

### 3.3 System Testing

**Purpose:** Validate complete, integrated system against requirements.

**Scope:**
- End-to-end gameplay flows (all 3 levels)
- Complete turn cycle (observe → decide → execute → review)
- Full save/load cycle across sessions
- All random events and their impacts
- Assessment report generation
- Hindi language toggle throughout application

**Tools:** Cypress, Manual testing

**Responsibility:** QA Engineer + Game Designer

**Entry Criteria:** All integration tests passing, feature complete

**Exit Criteria:**
- All system test cases pass
- Performance metrics met
- No P0/P1 bugs open
- Educational objectives validated

**Key Test Scenarios:**
1. Complete Level 1 from start to graduation
2. Experience bankruptcy and verify game over state
3. Trigger all 20 random events across multiple playthroughs
4. Switch language mid-game and verify consistency
5. Play offline for 10 turns, reconnect, sync successfully
6. Generate assessment report after completing Level 2

---

### 3.4 Acceptance Testing

**Purpose:** Confirm system meets business and educational requirements.

**Scope:**
- Learning objective achievement
- Faculty workflow integration
- Student user experience
- Curriculum alignment
- Accessibility for diverse learners

**Participants:** Faculty members, Students (beta testers), Industry advisors

**Responsibility:** Product Owner + Academic Advisor

**Entry Criteria:** System testing complete, no critical bugs

**Exit Criteria:**
- >90% of acceptance criteria met
- Faculty approve for classroom use
- Student satisfaction >4.0/5.0
- Sponsor sign-off

**Format:** Structured UAT sessions with task-based scenarios

---

## 4. Testing Types

### 4.1 Functional Testing

**Objective:** Verify all features work as specified.

**Test Cases:** (Sample - full suite in Test Management Tool)

| ID | Feature | Test Case | Expected Result | Priority |
|----|---------|-----------|-----------------|----------|
| **F01** | Turn Progression | Click "Next Month" button advances game by 1 month | Date increments, resources consumed, events triggered | P0 |
| **F02** | BPA Purchase | Purchase RPA bot with sufficient funds | Cash decreases, bot active, admin cost reduces next turn | P0 |
| **F03** | BPA Purchase | Attempt purchase with insufficient funds | Transaction rejected, error message shown, cash unchanged | P1 |
| **F04** | MPA Project | Start warehouse expansion project | Gantt chart appears, monthly burn begins, no immediate benefit | P0 |
| **F05** | Random Events | Trigger "Monsoon Delay" event | Shipping delayed 1 turn, penalty applied, notification shown | P1 |
| **F06** | PLI Incentive | Achieve production threshold with high-tech machinery | 4-6% cashback applied, badge unlocked | P1 |
| **F07** | Language Toggle | Switch to Hindi mid-game | All UI text translates, numbers/formatting unchanged | P1 |
| **F08** | Save/Load | Save game, close browser, reopen, load | Game state restored exactly as saved | P0 |
| **F09** | Assessment Report | Complete Level 1, generate report | PDF shows scores, recommendations, learning insights | P1 |
| **F10** | Mobile Responsive | Access on 320px width device | All features accessible, no horizontal scroll, readable text | P0 |

---

### 4.2 Performance Testing

**Objective:** Ensure acceptable performance under various conditions.

**Test Scenarios:**

| Scenario | Tool | Success Criteria | Frequency |
|----------|------|------------------|-----------|
| **Page Load (4G)** | Lighthouse | <3 seconds First Contentful Paint | Per release |
| **Page Load (3G)** | Lighthouse + Network throttling | <5 seconds FCP, <8 seconds Interactive | Per release |
| **Page Load (2G)** | WebPageTest | <10 seconds FCP, graceful degradation | Monthly |
| **Concurrent Users** | k6 / Artillery.io | Support 500 concurrent users with <2s response | Before launch |
| **Long Session** | Manual + Memory profiling | No memory leaks after 2 hours continuous play | Per major release |
| **Large Save File** | Manual | Load/save with 50+ turns of data in <2 seconds | Per release |
| **Low-End Device** | Real device testing (Moto G4) | Maintain 30 FPS, no crashes | Per sprint |

**Performance Budget:**
- JavaScript bundle: <500 KB (gzipped)
- CSS: <100 KB (gzipped)
- Images: <1 MB total per level
- Initial load: <1 MB total

---

### 4.3 Compatibility Testing

**Device Matrix:**

| Device Category | Specific Devices | OS Versions | Priority |
|-----------------|------------------|-------------|----------|
| **Budget Android** | Moto G4, Redmi 9A | Android 8-11 | P0 |
| **Mid-Range Android** | Samsung Galaxy M31, OnePlus Nord | Android 10-13 | P0 |
| **High-End Android** | Samsung S21, Pixel 6 | Android 12-14 | P1 |
| **iOS** | iPhone SE (2nd gen), iPhone 12 | iOS 14-17 | P1 |
| **Desktop** | Various (college labs) | Windows 10/11, macOS | P0 |
| **Tablets** | iPad 8th gen, Samsung Tab A | iPadOS, Android | P2 |

**Browser Matrix:**

| Browser | Versions | Priority |
|---------|----------|----------|
| Chrome | Last 2 versions | P0 |
| Firefox | Last 2 versions | P0 |
| Safari | Last 2 versions | P0 |
| Edge | Last 2 versions | P1 |
| Samsung Internet | Last 2 versions | P2 |

---

### 4.4 Usability Testing

**Objective:** Ensure intuitive, engaging user experience for target audience.

**Participants:** 10-15 students per testing round (mix of engineering and management backgrounds)

**Method:** Moderated remote sessions via Zoom, think-aloud protocol

**Tasks to Observe:**
1. Complete first turn without help
2. Identify bottleneck in production line
3. Purchase first BPA upgrade
4. Start an MPA project
5. Respond to a random event
6. Check progress dashboard
7. Save and exit game
8. Generate assessment report

**Metrics:**
- Task success rate (% completed without assistance)
- Time on task (seconds)
- Error rate (incorrect actions)
- Satisfaction rating (1-5 scale after each task)
- System Usability Scale (SUS) score at end

**Success Criteria:**
- >85% task success rate
- SUS score >68 (above average)
- No critical usability issues identified

---

### 4.5 Accessibility Testing

**Objective:** Ensure game is usable by students with disabilities.

**Standards:** WCAG 2.1 Level AA

**Testing Methods:**
- Automated scanning (Axe, WAVE)
- Manual keyboard navigation testing
- Screen reader testing (NVDA, VoiceOver)
- Color contrast analysis
- Cognitive load assessment

**Key Requirements:**
- All interactive elements keyboard accessible
- Focus indicators visible
- Alt text for all meaningful images
- Color not sole means of conveying information
- Text resizable to 200% without loss of functionality
- Captions for any video/audio content
- Clear, simple language (especially Hindi translations)

---

### 4.6 Localization Testing

**Objective:** Ensure Hindi translation is accurate, culturally appropriate, and technically functional.

**Test Areas:**
- All UI text translated correctly
- No text overflow or truncation (Hindi can be longer)
- Date, time, currency formats appropriate (₹ symbol, DD/MM/YYYY)
- Cultural references make sense to Indian students
- No offensive or inappropriate content
- Technical terms translated consistently
- Font rendering clear and readable

**Reviewers:** Native Hindi speaker with technical background + Education specialist

---

## 5. Defect Management

### 5.1 Severity Classification

| Severity | Definition | Examples | Response Time | Resolution Target |
|----------|------------|----------|---------------|-------------------|
| **P0 - Critical** | System crash, data loss, security breach, game-breaking bug | Game won't load, save file corrupted, cheating exploit | <4 hours | 24 hours |
| **P1 - High** | Major feature broken, significant gameplay impact | BPA upgrade doesn't apply, MPA project stuck, incorrect calculations | <8 hours | 72 hours |
| **P2 - Medium** | Feature impaired, workaround exists | Chart not displaying, Hindi text misaligned on one screen | <24 hours | 1 week |
| **P3 - Low** | Minor bug, cosmetic issue, typo | Color inconsistency, minor grammar error | <72 hours | Next release |

### 5.2 Defect Lifecycle

```
New → Triage → In Progress → Fixed → Verified → Closed
              ↓
          Reopened (if verification fails)
```

**Triage Process:**
1. QA Lead reviews new defects daily
2. Assign severity and priority
3. Assign to appropriate developer
4. Add to sprint backlog or deferred list

**Priority vs. Severity:**
- **Severity:** Technical impact on system
- **Priority:** Business/educational urgency

Example: A typo in an obscure screen might be P3 severity but P1 priority if it's culturally insensitive.

---

### 5.3 Defect Tracking Tool

**Tool:** Jira

**Required Fields:**
- Summary (clear, concise description)
- Description (steps to reproduce, expected vs. actual result)
- Severity (P0-P3)
- Priority (P0-P3)
- Environment (device, OS, browser, network condition)
- Screenshot/Video (always for visual bugs)
- Console logs (for technical issues)
- User impact (how many students affected)

---

## 6. Test Environment

### 6.1 Environment Configuration

| Environment | Purpose | Access | Data |
|-------------|---------|--------|------|
| **Development** | Developer testing, unit tests | Dev team only | Mock data |
| **Staging** | Integration testing, UAT | QA, PM, selected stakeholders | Anonymized production-like data |
| **Production** | Live beta testing, final validation | All users (controlled rollout) | Real student data |

### 6.2 Test Data Management

**Principles:**
- Never use real student data in dev/staging
- Create realistic synthetic data covering edge cases
- Maintain data sets for: new user, mid-game, end-game, bankruptcy scenario
- Include diverse scenarios: high performer, struggling student, cheater patterns

**Data Sets:**
1. **Fresh Start:** New game, turn 0
2. **Mid-Game Success:** Turn 18, profitable, ahead on projects
3. **Mid-Game Struggle:** Turn 18, cash flow problems, behind schedule
4. **Edge Cases:** Maximum upgrades, maximum debt, maximum inventory
5. **Event Testing:** Each random event triggered and saved

---

## 7. Test Automation Strategy

### 7.1 Automation Pyramid

```
        /\
       /  \      E2E Tests (Cypress) - 10%
      /----\    
     /      \   Integration Tests (Jest) - 30%
    /--------\  
   /          \ Unit Tests (Jest) - 60%
  /------------\
```

### 7.2 What to Automate

**Automate:**
- All unit tests for mathematical functions
- Critical user journeys (login, play turn, save, load)
- Regression test suite for core features
- API/data layer tests
- Performance benchmark tests

**Manual Testing:**
- Exploratory testing
- Usability testing
- Visual/UI polish verification
- Cultural appropriateness checks
- One-time setup/configuration tests

### 7.3 CI/CD Integration

**Pipeline Stages:**
1. **Commit:** Run linting, type checking
2. **Build:** Compile TypeScript, create bundles
3. **Unit Tests:** Run Jest test suite (must pass 100%)
4. **Integration Tests:** Run API and component integration tests
5. **Deploy to Staging:** Automatic if all tests pass
6. **E2E Tests:** Run Cypress suite on staging
7. **Performance Tests:** Run Lighthouse audits
8. **Deploy to Production:** Manual approval required

**Tools:** GitHub Actions, Cypress, Jest

---

## 8. Beta Testing Program

### 8.1 Beta Phases

| Phase | Duration | Participants | Goal |
|-------|----------|--------------|------|
| **Alpha** | 2 weeks | Dev team + 5 faculty | Core functionality, game balance |
| **Closed Beta** | 4 weeks | 50 students (2 institutions) | Educational effectiveness, engagement |
| **Open Beta** | 6 weeks | 200+ students (5+ institutions) | Scalability, diverse feedback, final polish |

### 8.2 Beta Feedback Collection

**Methods:**
- In-app feedback button (one-click bug report + comment)
- End-of-session survey (3 questions max)
- Weekly focus groups (volunteer students)
- Faculty observation logs
- Analytics dashboard (engagement, drop-off points)

**Feedback Triage:**
- Daily review of bug reports
- Weekly synthesis of qualitative feedback
- Bi-weekly prioritization meeting with product team

---

## 9. Quality Gates

### 9.1 Sprint Completion Criteria

Before a sprint is considered complete:
- [ ] All committed user stories meet acceptance criteria
- [ ] All new code has unit tests with >80% coverage
- [ ] Integration tests passing for new features
- [ ] No new P0/P1 bugs introduced
- [ ] Code reviewed and approved by peer
- [ ] Deployed to staging environment
- [ ] Demoed to stakeholders in sprint review

### 9.2 Release Readiness Criteria

Before production release:
- [ ] All system tests passed
- [ ] UAT sign-off from faculty representatives
- [ ] Performance benchmarks met (load time, FPS)
- [ ] Accessibility audit passed (WCAG AA)
- [ ] Security scan completed, no vulnerabilities
- [ ] Backup and rollback plan tested
- [ ] Support documentation updated
- [ ] Stakeholder communication sent

---

## 10. Roles & Responsibilities

| Role | QA Responsibilities |
|------|---------------------|
| **Project Manager** | Ensure QA activities scheduled, remove blockers, communicate quality status |
| **Product Owner** | Define acceptance criteria, prioritize bugs, approve UAT results |
| **Lead Developer** | Enforce unit testing, code review for quality, fix critical bugs |
| **Developers** | Write unit tests, fix assigned bugs, participate in testing |
| **QA Engineer** | Design test cases, execute system tests, manage defect tracking, report quality metrics |
| **Game Designer** | Validate educational objectives, review cultural appropriateness, participate in playtesting |
| **UI/UX Designer** | Verify design implementation, conduct usability testing, fix accessibility issues |
| **Academic Advisor** | Review learning alignment, coordinate faculty beta testers, validate assessment reports |
| **All Team Members** | Report bugs found, participate in exploratory testing sessions |

---

## 11. Quality Metrics Dashboard

**Weekly Reporting:**

| Metric | Current | Target | Trend | Status |
|--------|---------|--------|-------|--------|
| Open P0 Bugs | 0 | 0 | → | ✅ |
| Open P1 Bugs | 2 | <3 | ↓ | ✅ |
| Test Coverage | 82% | >80% | ↑ | ✅ |
| Avg Load Time (3G) | 4.2s | <5s | → | ✅ |
| Sprint Velocity | 42 pts | 40 pts | ↑ | ✅ |
| Beta Satisfaction | 4.1/5 | >4.0 | → | ✅ |

**Tools:** Jira Dashboard, Google Data Studio

---

## 12. Document Control

| Version | Date | Author | Changes | Approved By |
|---------|------|--------|---------|-------------|
| 1.0 | May 2024 | QA Lead | Initial creation | Project Manager |

**Review Schedule:** End of each phase (Pre-production, Alpha, Beta, Launch)

**Distribution:** Project Team, QA Team, Stakeholders

**Storage:** [Google Drive Link] / Project Management / Quality Assurance

---

## Appendix A: Test Case Template

```markdown
### Test Case ID: [TC-XXX]

**Feature:** [Feature Name]

**Description:** [Brief description of what is being tested]

**Preconditions:**
- [Condition 1]
- [Condition 2]

**Test Steps:**
1. [Step 1]
2. [Step 2]
3. [Step 3]

**Expected Result:**
[Detailed description of expected outcome]

**Actual Result:**
[To be filled during execution]

**Status:** Pass / Fail / Blocked

**Severity:** P0 / P1 / P2 / P3

**Environment:**
- Device: 
- OS: 
- Browser: 
- Network: 

**Screenshot/Video:** [Link if applicable]

**Notes:** [Any additional observations]
```

---

## Appendix B: Bug Report Template

```markdown
### Bug ID: [BUG-XXX]

**Summary:** [Clear, concise title]

**Description:**
[Detailed description of the issue]

**Steps to Reproduce:**
1. [Step 1]
2. [Step 2]
3. [Step 3]

**Expected Behavior:**
[What should happen]

**Actual Behavior:**
[What actually happens]

**Frequency:** Always / Intermittent (X% of time)

**Environment:**
- Device: 
- OS: 
- Browser: 
- Network: 
- Game State: [Turn number, level, etc.]

**Impact:**
[How this affects students/gameplay]

**Attachments:**
- [ ] Screenshot
- [ ] Video recording
- [ ] Console logs
- [ ] Save file

**Reported By:** [Name]
**Date:** [Date]
```
