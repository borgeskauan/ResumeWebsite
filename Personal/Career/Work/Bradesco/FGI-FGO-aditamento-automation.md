# Bradesco — FGI/FGO Contract Amendment Automation

**Career record — internal working notes; not a public case study.**  
**Role context:** IT Analyst (Pleno), Backend / Financial Systems  
**Period:** Aug 2025–present  
**Domain:** Post-sale financial operations, guarantee-backed credit, contract amendments (aditamento)

This record captures the user's contribution, the business process, engineering work, observed results, ownership boundaries, and interview/CV material. It is intentionally fuller than a résumé entry. Review confidentiality before extracting public content.

## 1. Business problem and context

A high-volume contract-amendment (aditamento) operation involving guarantee-backed credit contracts needed to process requests at a much higher pace. The workflow was operationally distributed across ServiceNow demand, Operations (ON), and mainframe simulation/implementation. Incoming demand could create substantial backlogs and was being processed in batches/rounds rather than through an always-on automated pipeline.

- Demand was submitted through ServiceNow tickets.
- Operations (ON) gathered the ticket information and files and sent the input to the processing team.
- The team ran the simulation on the mainframe and returned the installment/parcel-flow result.
- ON prepared the amendment document (minuta) and sent it for customer signature.
- After formalization, a new ticket initiated the implementation step in the mainframe.
- The automated execution remained operator-triggered and coordinated with ON; it was not an online/listener service.

The eligible population was discussed as tens of thousands of contracts (potentially >50,000), with actual incoming demand varying over time. A recent wave involved a backlog in the thousands, while subsequent demand was described as hundreds of requests per day. These figures are context estimates and must be confirmed/approved before external use.

## 2. The outcome

### Capacity improvement

The key throughput improvement was approximately **10×**:

- Before: roughly **40–50 contracts/hour**.
- After: roughly **400–500 contracts/hour**.

This improvement applied to the automated simulation and mainframe implementation processing path. The result significantly increased capacity and changed the operational scaling approach: parallelizing executors/computers became less central than first improving the throughput of a single execution path. A second computer was discussed as a way to increase capacity further, but the headline improvement was achieved by optimizing the flow.

This is an observed throughput/capacity result—not a claim that the whole business process became fully touchless or that end-to-end customer turnaround time improved by the same factor.

## 3. What Kauan personally contributed

### Performance investigation and optimization

- Took the lead in identifying and implementing the throughput improvement in the simulation and mainframe-implementation automation.
- Investigated execution behavior and bottlenecks rather than assuming that adding parallel computers was the only way to scale.
- Reduced unnecessary terminal interactions, repeated readiness/screen checks, reads, and wait/timeout overhead in the automation path (details should remain generalized publicly).
- Used measurement and execution evidence to evaluate changes and focus on the actual bottleneck.
- The improvement made it possible to process substantially more contracts with fewer execution resources.

### Application maintenance and operational improvement

- Worked within and improved a legacy automation application with substantial technical debt.
- Refactored/removing redundant code and reducing complexity in the application as part of ongoing maintenance (specific line-count figures are approximate and optional for CV use).
- Added SQLite-backed execution persistence based on previously JSON-oriented execution records, supporting querying and analysis of runs instead of relying exclusively on flat files.
- Improved error investigation/reporting: surfaced contracts that failed without an explanatory reason in the main report, with supporting context to diagnose failures.
- Worked toward separating execution logs from input/output artifacts and normalizing older run data for more useful observability.
- Investigated inconsistent run completion behavior, including executions that appeared to finish early despite reporting completion, and worked toward validating larger batches reliably.
- Validated business and data edge cases, including installment-blocking/unblocking behavior, alphanumeric conformity, and checking calculation/implementation outputs. These are detailed internal process notes; do not publish specifics.

### AI-assisted engineering

- Used AI tools as an engineering aid for log analysis, investigation, and code work, while independently directing the investigation and validating outcomes.
- Applied performance-analysis practices learned from personal payment-system experiments to a real operational workflow.

## 4. Ownership: what was end-to-end and what was not

**Kauan owned the automation's implementation and performance work—not the entire business process.**

Contribution included investigating the automation behavior, implementing optimizations, maintaining/refactoring the application, improving execution data and diagnostics, and validating processing results.

The overall customer/business journey crossed team boundaries. Operations (ON) handled ticket/file preparation, customer-facing document generation and signature coordination. ServiceNow intake/integration and the surrounding process were owned by other groups. The user's team handled mainframe-side simulation/implementation automation, but execution was still operator-coordinated and required upstream/downstream operational handoffs.

This distinction is important for truthful CV/interview wording: emphasize end-to-end ownership **within the automation/technical workstream**, while not claiming ownership of the entire aditamento process, its business rules, upstream ticket orchestration, customer communication, or the mainframe platform.

## 5. Scale and operational significance

- Contract population was described as tens of thousands of eligible contracts, with estimates up to/above 50k.
- Demand fluctuated; one backlog wave was in the thousands, and more recent daily volume was reported in the hundreds.
- Throughput improvement from ~40–50 to ~400–500/hour allowed a single execution resource to handle a volume that previously motivated parallelization.
- Manual handling was estimated to take around 10 minutes per contract, but this is a rough operational comparison and should not be presented as audited labor savings.
- Potential time/cost savings calculations were scenario estimates, not measured payroll savings or realized financial savings.

**Do not claim:** audited cost reduction, eliminated headcount, fully automated customer journey, 50,000 contracts already processed, or 10× improvement in customer turnaround time.

## 6. Responsibilities and boundaries (truthful framing)

### Direct work / ownership
- Mainframe automation execution path for simulation and implementation.
- Performance diagnosis and the principal throughput optimization.
- Application code maintenance/refactoring.
- Execution persistence, logs/diagnostics and failure analysis improvements.
- Testing and validation of behavior and processing results.

### Shared / broader team or cross-functional process
- Operational demand and prioritization.
- Coordination with Operations (ON).
- Mainframe environment and platform constraints.
- Business workflow and amendment policy.

### Outside my ownership
- ServiceNow intake and integrations.
- Customer communication, document generation, signature collection.
- Ownership of the entire end-to-end bank process.
- Architectural authority over the broader platform/org.

## 7. CV-ready material

### English — impact-led bullet
- **Increased throughput of a mainframe-integrated financial contract automation workflow by ~10× (from ~40–50 to ~400–500 contracts/hour)** by investigating execution bottlenecks and optimizing the automation path, materially expanding processing capacity.

### English — supporting bullet (use only if space permits)
- Improved maintainability and operational diagnosis of a legacy automation application through refactoring, execution-data persistence, and more actionable failure reporting.

### Portuguese — impact-led bullet
- **Aumentei em aproximadamente 10× a capacidade de processamento (de ~40–50 para ~400–500 contratos/hora)** em uma automação financeira integrada ao mainframe, investigando gargalos e otimizando o fluxo de execução.

### Portuguese — supporting bullet
- Aprimorei manutenção e diagnóstico operacional de uma aplicação legada por meio de refatoração, persistência dos dados de execução e relatórios de falhas mais acionáveis.

## 8. Interview story (STAR)

**Situation:** A contract-amendment operation had growing demand and automation throughput of roughly 40–50 contracts/hour, creating a bottleneck and making parallel execution seem necessary.

**Task:** Increase processing capacity while respecting the existing mainframe-integrated workflow and business process.

**Action:** Investigated execution performance, identified avoidable overhead in the terminal automation path, implemented optimizations, measured the results, and also improved maintainability, execution tracking, and failure diagnosis.

**Result:** Throughput reached approximately 400–500 contracts/hour (~10×). This significantly expanded processing capacity and reduced reliance on scaling through additional executors. The wider business journey still involved manual operational coordination and upstream/downstream handoffs.

## 9. Technical topics to substantiate in interviews

Prepare precise examples and evidence for:
- How performance was measured before/after, and which bottleneck was found.
- Which terminal interactions/checks were unnecessary and why removing them was safe.
- How correctness was protected while optimizing execution.
- Failure modes, retries/timeouts, partial completion, and duplicate processing.
- Persistence schema and why SQLite was introduced.
- What refactoring was done and why it improved maintainability.
- How the automation's limits and operator coordination differ from a fully automated service.

## 10. Confidentiality and external-use checklist

This document is a private career record. Before publishing or sharing:
- Confirm that approximate throughput figures and workflow description are permissible.
- Keep internal fund/product identifiers, contract data, screenshots, customer details, ticket IDs, and system names out.
- Avoid publishing source code, logs, mainframe screens, internal architecture diagrams, or exact operational procedures.
- Treat workload/backlog and eligible-population figures as confidential unless explicitly approved.
- CV and interview narratives should describe the business outcome and generalized engineering contribution without revealing sensitive bank information.

## 11. Follow-up evidence to add later

- Dates or release milestones for the performance improvement.
- Reproducible measurement methodology and comparable before/after runs.
- Specific failure/diagnostic improvement examples (sanitized).
- Details of tests/validation and safeguards for correctness.
- Approved workload/volume context, if available.
