<div align="center">

# 🛡️ NIST CSF 2.0 Cybersecurity Risk Assessment

### Governance, Risk & Compliance · Control Mapping · Remediation Planning

![Framework](https://img.shields.io/badge/NIST-CSF%202.0-2563EB)
![GRC](https://img.shields.io/badge/GRC-Risk%20Assessment-16A34A)
![Status](https://img.shields.io/badge/Status-Completed-16A34A)

</div>

![Project overview](assets/project-cover.svg)

**Evidence:** Six project screenshots are referenced inline below. The image files are pending upload.

## Table of contents

- [Project overview](#project-overview)
- [Results at a glance](#results-at-a-glance)
- [Implementation and evidence](#implementation-and-evidence)
- [Lessons learned](#lessons-learned)
- [Skills demonstrated](#skills-demonstrated)
- [Scope and limitations](#scope-and-limitations)

## Project overview

This guided GRC portfolio simulation evaluates cybersecurity risks for Greenfield & Associates, a fictional 50-person accounting firm handling client tax records, financial statements, payroll information and employee PII. The environment includes cloud accounting software, an on-premises file server and remote VPN access.

**Outcome:** A structured asset inventory, prioritized risk register, NIST CSF 2.0 category-level gap analysis, leadership executive summary and Plan of Action and Milestones (POA&M).

**Tools:** Google Sheets · Google Docs · NIST CSF 2.0 · GitHub

## Results at a glance

| Metric | Result |
| --- | ---: |
| Assets inventoried | 12 |
| Risks assessed | 14 |
| CSF categories assessed | 22 |
| Critical and High risks addressed in POA&M | 12 |
| Planned remediation milestones | 36 |
| Projected aggregate score reduction (treated risks) | 48.9% |

## Implementation and evidence

### 0. Set up the GRC workspace

I created the three initial assessment tabs and an executive summary template in Google Docs. The fourth worksheet, POA&M, was added after the risk and gap analysis.

![Executive summary workspace template](screenshots/01-workspace.png)

**Evidence:** The document template establishes the four leadership reporting sections.

**Why it matters:** A consistent workspace makes the assessment traceable from asset identification through remediation.

### 1. Establish assessment scope and inventory assets

![ Asset inventory with classifications and owners ](screenshots/02-asset-inventory.png)

**Evidence:** The spreadsheet shows the fictional company profile and 12 assets, including restricted financial and tax data.

**Why it matters:** Knowing what the organization owns and who is accountable helps prioritize protection.

The inventory documents asset IDs, names, categories, descriptions, sensitivity classifications and accountable owners. It contains three hardware assets, three software/service assets, four data assets and two personnel assets. Restricted tax, financial and payroll records receive particular attention.

### 2. Identify and prioritize cybersecurity risks

![ Risk register with calculated and color-coded severity ](screenshots/03-risk-register.png)

**Evidence:** The register displays threat events, vulnerabilities, business consequences, likelihood, impact and calculated risk levels.

**Why it matters:** Consistent scoring directs limited resources toward the most consequential risks.

A risk statement links threat source, threat event, vulnerability and business consequence. Likelihood and impact are rated from 1 to 5; the score is their product. Spreadsheet formulas calculate severity and conditional formatting highlights priority.

| Likelihood ↓ / Impact → | 1 | 2 | 3 | 4 | 5 |
| --- | ---: | ---: | ---: | ---: | ---: |
| 5 | 5 | 10 | 15 | 20 | 25 |
| 4 | 4 | 8 | 12 | 16 | 20 |
| 3 | 3 | 6 | 9 | 12 | 15 |
| 2 | 2 | 4 | 6 | 8 | 10 |
| 1 | 1 | 2 | 3 | 4 | 5 |

**Severity:** Low 1–4; Moderate 5–9; High 10–14; Critical 15–25.

| Leading risk | Score | Primary function |
| --- | ---: | --- |
| R-002: Phishing theft of privileged credentials | 20 | Protect |
| R-003: Exploitation of an unpatched VPN | 20 | Protect |
| R-004: Unauthorized alteration of financial statements | 20 | Protect |
| R-005: Workstation ransomware | 16 | Protect |
| R-001: Exposure of unencrypted file-server data | 15 | Protect |
| R-007: Accidental disclosure of tax records | 15 | Protect |

Risk distribution: 6 Critical, 6 High, 1 Moderate, 1 Low.

### 3. Map security gaps to NIST CSF 2.0

![ NIST CSF 2.0 controls mapping ](screenshots/04-controls-mapping.png)

**Evidence:** The mapping shows category IDs, implementation statuses, current controls, gaps and related risks.

**Why it matters:** Connecting risks to framework outcomes makes remediation traceable.

The controls mapping evaluates all 22 framework categories across six functions. Each row documents implementation status, current control, gap description and relevant risk IDs.

| Function | Partial | Not implemented |
| --- | ---: | ---: |
| Govern | 4 | 2 |
| Identify | 2 | 1 |
| Protect | 4 | 1 |
| Detect | 0 | 2 |
| Respond | 1 | 3 |
| Recover | 1 | 1 |
| **Total** | **12** | **10** |

Detect is the weakest function by proportion of unimplemented categories. Key recommendations include MFA, security awareness training, patch management, encryption, centralized monitoring, incident response and tested recovery.

### 4. Communicate findings to leadership

![ Executive summary with key findings and recommendations ](screenshots/05-executive-summary.png)

**Evidence:** The report presents the risk distribution, weakest CSF function and prioritized recommendations.

**Why it matters:** Leadership needs business-focused findings to allocate resources and make decisions.

The executive summary translates technical findings into business consequences and prioritizes five recommendations by effort. It also identifies relevant taxpayer-data protection guidance, including the FTC Safeguards Rule and IRS Publication 4557.

### 5. Develop a Plan of Action and Milestones (POA&M)

![ POA&M treatment milestones and projected residual risk ](screenshots/06-poam.png)

**Evidence:** The worksheet shows mitigation decisions, deadlines, owners and projected residual scores for prioritized risks.

**Why it matters:** A treatment plan creates measurable accountability beyond identifying gaps.

All 12 Critical and High risks receive a proposed mitigation treatment, three verifiable milestones, target dates and an accountable owner. Residual likelihood and impact estimates drive automatic residual scores and severity ratings.

| Severity | Before treatment | Projected after treatment |
| --- | ---: | ---: |
| Critical | 6 | 0 |
| High | 6 | 4 |
| Moderate | 0 | 8 |
| Low | 0 | 0 |

The aggregate score for the treated risks decreases from **176 to a projected 90 (48.9%)**. This is a planning metric, not a measured reduction in breach probability. The two original lower-priority risks are outside the treatment scope.

## Lessons learned

- Asset sensitivity and business consequences help prioritize risk beyond technical severity alone.
- Mapping risks to CSF categories connects findings to actionable security outcomes.
- Remediation requires accountable owners, realistic deadlines and evidence of milestone completion.
- Residual risk should be reassessed after implementation rather than assumed to disappear.
- Spreadsheet formulas and consistent thresholds make the assessment reproducible.

## Skills demonstrated

Cybersecurity risk assessment · Governance, Risk & Compliance (GRC) · NIST CSF 2.0 · Asset classification · Control gap analysis · Qualitative risk scoring · Risk treatment · POA&M · Executive reporting · Spreadsheet automation

## Scope and limitations

This is an AI-assisted, guided educational simulation, not a production audit or compliance certification. Control statuses and residual risk scores include documented assumptions. Planned controls have not been deployed or validated against a real organization. The screenshot paths are prepared for the supplied evidence package; images will render once those files are uploaded to the repository.

## References and attribution

- [NextWork project guide](https://nextwork.ai/projects/50f9268b-37cc-4381-9d2e-7c3541af7ced) — guided lab scenario; this README is independently worded.
- [NIST Cybersecurity Framework](https://www.nist.gov/cyberframework)
- [FTC Safeguards Rule](https://www.ecfr.gov/current/title-16/chapter-I/subchapter-C/part-314)
- [IRS Publication 4557](https://www.irs.gov/pub/irs-pdf/p4557.pdf)
