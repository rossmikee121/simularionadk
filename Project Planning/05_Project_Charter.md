# Project Charter: Smart Factory BPA/MPA Simulator (Make in India Edition)

## 1. Executive Summary

**Project Name:** Smart Factory - Business Process Automation & Major Projects Association Simulator  
**Version:** 1.0 (Make in India Edition)  
**Sponsor:** [Educational Institution/Department Head]  
**Project Manager:** [To Be Assigned]  
**Date Created:** May 2024  
**Target Launch:** Academic Year 2024-2025

### 1.1 Business Case
Indian manufacturing education lacks interactive, context-aware simulation tools that reflect real-world challenges faced by MSMEs and large enterprises under the "Make in India" initiative. Current solutions are either too generic (Western-centric) or too theoretical. This web-based simulation game will bridge the gap between academic theory and industrial practice for 500+ students annually across engineering and management programs.

### 1.2 Problem Statement
- Students graduate without practical understanding of BPA, MPA, and Operations integration
- Existing simulators don't reflect Indian regulatory environment (GST, PLI schemes, labor laws)
- No mobile-accessible, low-bandwidth educational tools for diverse Indian student demographics
- Gap between "jugaad" mindset and systematic process improvement methodologies

### 1.3 Solution Overview
A three-level progressive simulation game where students:
- **Level 1:** Manage a small workshop in an Indian industrial cluster (Okhla/Peenya)
- **Level 2:** Scale to an Electronics Manufacturing Cluster with PLI incentives
- **Level 3:** Operate a global export unit in SEZ with complex MPA projects

---

## 2. Project Objectives (SMART)

| Objective | Metric | Target | Timeline |
|-----------|--------|--------|----------|
| **Learning Effectiveness** | Student comprehension score improvement | +40% vs. traditional teaching | End of Semester 1 |
| **Engagement** | Average session duration | >45 minutes per session | Continuous |
| **Accessibility** | Mobile compatibility | 100% responsive on Android devices | Sprint 3 |
| **Localization** | Hindi language support | Complete UI translation | Sprint 4 |
| **Performance** | Load time on 3G networks | <5 seconds initial load | Sprint 2 |
| **Adoption** | Number of institutions using | 5+ universities/polytechnics | 6 months post-launch |

---

## 3. Scope Definition

### 3.1 In-Scope
✅ Web-based simulation game (React/TypeScript)  
✅ Three progressive gameplay levels (MSME → Cluster → Global)  
✅ Indian-specific mechanics (PLI, GST, Jugaad vs Systematic)  
✅ BPA upgrade system (10+ automation tools)  
✅ MPA project module (5+ major projects)  
✅ Operations engine with Little's Law, OEE, Takt Time  
✅ Random event system (20+ India-specific scenarios)  
✅ Bilingual interface (English/Hindi)  
✅ Teacher dashboard with analytics  
✅ Student progress tracking and assessment reports  
✅ Mobile-responsive design  
✅ Offline capability (IndexedDB)  

### 3.2 Out-of-Scope
❌ 3D graphics or Unity/Unreal engine development  
❌ Multiplayer or competitive modes (Phase 1)  
❌ VR/AR integration  
❌ Physical hardware integration (IoT devices)  
❌ Corporate training version (separate project)  
❌ Regional languages beyond Hindi (Phase 2)  
❌ Advanced AI-driven adaptive learning (Phase 2)  

---

## 4. Key Deliverables

| Deliverable | Description | Due Date | Owner |
|-------------|-------------|----------|-------|
| **D1: Mathematical Engine** | Excel prototype + TypeScript implementation | Week 4 | Lead Developer |
| **D2: Core Gameplay Loop** | Turn-based simulation with basic UI | Week 8 | Development Team |
| **D3: Content Database** | All BPA upgrades, MPA projects, events | Week 10 | Game Designer |
| **D4: Complete UI/UX** | Three-tab dashboard with charts | Week 14 | UI/UX Designer |
| **D5: Localization** | Hindi translation complete | Week 16 | Content Team |
| **D6: Assessment Module** | Auto-generated reports for teachers | Week 18 | Lead Developer |
| **D7: Beta Release** | Playable version for 50 students | Week 20 | Project Manager |
| **D8: Production Launch** | Deployed on institutional servers | Week 22 | DevOps |

---

## 5. Stakeholder Register

| Stakeholder | Role | Interest Level | Influence | Expectations |
|-------------|------|----------------|-----------|--------------|
| **Department Head** | Sponsor | High | High | Improved student outcomes, publication opportunities |
| **Faculty Members** | End Users | High | Medium | Easy integration into curriculum, grading support |
| **Students** | Primary Users | High | Low | Engaging, mobile-friendly, relevant to Indian context |
| **IT Department** | Technical Support | Medium | High | Low maintenance, secure, scalable |
| **Industry Partners** | Advisors | Medium | Medium | Real-world accuracy, recruitment pipeline |
| **Development Team** | Executors | High | Medium | Clear requirements, realistic timelines |
| **Accreditation Bodies** | Regulators | Low | High | Alignment with NBA/NAAC outcomes |

---

## 6. Budget Estimate

| Category | Item | Estimated Cost (INR) | Notes |
|----------|------|---------------------|-------|
| **Personnel** | Project Manager (20 weeks) | ₹4,00,000 | Part-time (10 hrs/week) |
| **Personnel** | Lead Developer (20 weeks) | ₹6,00,000 | Full-time equivalent |
| **Personnel** | UI/UX Designer (8 weeks) | ₹2,00,000 | Contract basis |
| **Personnel** | Game Designer/Educator (10 weeks) | ₹2,50,000 | Part-time |
| **Infrastructure** | Cloud Hosting (1 year) | ₹50,000 | AWS/Azure student tier |
| **Infrastructure** | Domain & SSL | ₹10,000 | Annual renewal |
| **Tools** | Jira/Figma Licenses | ₹60,000 | Educational discounts |
| **Testing** | Student Incentives (Beta) | ₹25,000 | Gift cards for feedback |
| **Contingency** | 15% of total | ₹2,38,500 | Risk buffer |
| **TOTAL** | | **₹18,33,500** | ~$22,000 USD |

*Note: Costs can be reduced 60% if developed as internal student project with faculty supervision.*

---

## 7. High-Level Timeline

```
Week 1-4:   Pre-Production & Math Validation [████░░░░░░░░░░░░░░░░]
Week 5-8:   Sprint 0-2: Core Engine [░░████░░░░░░░░░░░░░░░░]
Week 9-12:  Sprint 3-5: BPA/MPA Modules [░░░░████░░░░░░░░░░░░░░]
Week 13-16: Sprint 6-8: UI & Localization [░░░░░░████░░░░░░░░░░]
Week 17-20: Sprint 9-10: Testing & Polish [░░░░░░░░████░░░░░░░░]
Week 21-22: Deployment & Training [░░░░░░░░░░████░░░░░░░░]
```

**Critical Path:** Mathematical Engine → Core Loop → Content Integration → User Testing

---

## 8. Success Criteria

### 8.1 Technical Success
- [ ] Zero critical bugs at launch (P0/P1 severity)
- [ ] Page load <5s on 3G connection
- [ ] 99.5% uptime during academic semesters
- [ ] Works on Chrome, Firefox, Safari, and mobile browsers

### 8.2 Educational Success
- [ ] 75% of students achieve "Proficient" rating in post-game assessment
- [ ] Faculty report 30% reduction in time spent explaining concepts
- [ ] Student satisfaction score >4.2/5.0
- [ ] Measurable improvement in exam scores vs. control group

### 8.3 Adoption Success
- [ ] 5+ institutions commit to pilot program
- [ ] 500+ active student users in first semester
- [ ] 80% student retention rate (complete all 3 levels)
- [ ] Positive industry partner feedback on student preparedness

---

## 9. Approval & Sign-Off

| Role | Name | Signature | Date |
|------|------|-----------|------|
| **Project Sponsor** | _________________ | ___________ | _______ |
| **Project Manager** | _________________ | ___________ | _______ |
| **Lead Developer** | _________________ | ___________ | _______ |
| **Academic Advisor** | _________________ | ___________ | _______ |

---

## 10. Change Control Process

Any changes to scope, timeline, or budget must follow this process:

1. **Change Request Form** submitted by stakeholder
2. **Impact Analysis** by Project Manager (timeline/budget/resource impact)
3. **Review Board** meeting (Sponsor + PM + Lead Developer)
4. **Decision** documented (Approve/Reject/Defer)
5. **Update** project documents and communicate to all stakeholders

*Threshold:* Changes >10% of budget or >2 weeks timeline require Sponsor approval.

---

**Document Control:**
- Version: 1.0
- Last Updated: May 2024
- Next Review: End of Sprint 2
- Distribution: Project Team, Sponsor, Academic Advisors
