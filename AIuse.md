# AI Use Documentation

- Project: Smart Parking Platform
- Course: CIS 4374 - Information Systems Project Management
- SRS Version: 2.0
- Date: December 3, 2026

## 1. Version 1.6 - Resource and Cost Planning

**Tool used:** ChatGPT.

**Prompts I used:**

- Help me set up a RACI matrix for the six roles working on the mobile app, backend APIs, Stripe payments and IoT integration.
- Help me build a bottom-up labor estimate and a separate non-labor budget for hosting, API usage and contingency.
- Help me establish a BAC and planned value by milestone, then explain useful SPI and CPI thresholds.
- "Compare 9.3."

**Why I used AI:** I wanted help checking the resource and cost sections and updating my existing SRS for the assignment without starting over.

**What I kept or changed:** I kept the six roles and my estimates of 940 labor hours, $58,400 in labor, $4,000 in non-labor costs and a 12% contingency reserve of $7,488. I did not use ChatGPT's alternative estimate of 1,620 hours and $96,400 in labor or its $14,000 non-labor estimate. I used its feedback to clarify the RACI matrix, communication paths, risk owners and EVM approach. The Version 1.6 funding total was $69,888.

## 2. Versions 1.9-2.0 - Expanding the Project

**Tools used:** ChatGPT for project review and prompt development; Google Gemini for the wireframe image.

**Prompts I used:**

- Review my SRS and point out the project sections that still need improvement. Build on my existing work.
- Check whether my parking process covers the full lifecycle, from checkout and payment to entry, extensions, cancellations, refunds, no-shows, overstays and exit.
- Help me check whether the team and its responsibilities still fit the expanded project.
- Help me create a prompt for a simple driver app and operator dashboard wireframe.
- Review competitor claims and functional requirements for accuracy and consistency.

**Why I used AI:** As the project grew, I wanted to connect the requirements, people, schedule and costs instead of treating each assignment as a separate document.

**What I kept or changed:** I kept the original Smart Parking Platform concept and expanded its coverage to include the full parking lifecycle. The final SRS has 20 use cases, a 57-story backlog and a nine-person core team. I reviewed suggested changes and kept the project decisions that fit my scope.

### Graphics developed with the expanded project

| Figure | Tool(s) | Prompt or request | Graphic retained |
|---|---|---|---|
| 1. Application wireframe | ChatGPT, Google Gemini | Create a conceptual wireframe using the SRS features, with two driver app screens and an operator dashboard. | Gemini generated a concept image for the driver app and operator portal. I kept it as a high-level visual, not a detailed prototype. [File: `images/system_concept_wireframe.jpg`](images/system_concept_wireframe.jpg) |
| 2. System architecture | ChatGPT, Mermaid | Diagram how the driver app and operator portal connect to a shared backend and database, plus the outside services. | Shows the mobile app, web portal, backend, database, Stripe, mapping, notifications and garage equipment. |
| 3a-3b. Parking lifecycle | ChatGPT, Mermaid | Map the main parking process and its exceptions, including payment, capacity, entry, extensions, overstays and verified departure. | Figure 3a covers search, reservation holds, payment, confirmation, cancellation and no-shows. Figure 3b covers entry, active sessions, extensions, overstays and departure. |
| 4. Work Breakdown Structure | ChatGPT, Mermaid | Turn my three-level WBS into a readable diagram without losing the work-package structure. | Shows nine major areas and 29 work packages, including the estimates for 21 feature-related work packages. |
| 5. Feature dependencies | ChatGPT, Mermaid | Show the main feature dependencies from my WBS, use cases and schedule. | Shows why reservation and payment precede QR entry, and why compatible garage equipment is needed to verify entry and occupancy. |

## 3. Version 2.1 - Final Review and Visual Plan

**Tools used:** ChatGPT for review and recommendations; Python and Matplotlib for charts.

**Prompts I used (summarized):**

- Review Sections 6.3 through the appendixes for mismatches in estimates, dependencies, schedule, backlog, risks, quality, costs, governance and closure.
- Review the SRS graphics for readability and recommend which to keep, revise, replace or remove.
- Combine the review into a practical revision plan, with each change's location and reason.
- Prepare graphic specifications that use the same project data as the SRS.

**Why I used AI:** I wanted one consistent final version rather than separate sections that disagreed about dates, story totals, roles or costs. I also wanted the graphics to explain the project more clearly.

**What I kept or changed:** I used the review to reconcile the schedule, backlog, risk and quality sections, resource allocations, budget and closure approach. I kept my requirements, story IDs, team assignments and project scope. The final budget uses $98,400 in labor, $4,000 in non-labor costs and a $12,288 contingency reserve, for a total of $114,688.

### Graphics refined for the final SRS

| Figure | Tool(s) | Prompt or request | Graphic retained |
|---|---|---|---|
| 6. Project Gantt chart | ChatGPT-assisted chart generation, Python/Matplotlib | Plot the 29 work packages, leads, dates, six sprint windows and eight milestones. Account for weekends and the November 26-27 holidays. | Replaced the earlier Gantt graphic with a chart showing the schedule, overlapping work and milestones. [File: `images/project_gantt.png`](images/project_gantt.png) |
| 13. Risk probability and impact matrix | ChatGPT-assisted chart generation, Python/Matplotlib | Visualize the project's 1-to-5 probability and impact scores using the risk bands in my register. | Shows Low (1-4), Medium (5-9), High (10-16) and Critical (17-25). [File: `images/risk_matrix.png`](images/risk_matrix.png) |
| 14. Organizational structure | ChatGPT, Mermaid | Arrange the sponsor, Project Manager, Product Owner, technical leads and development teams in an organizational chart. | Shows the reporting and team structure without repeating the resource table. |
| 15. Planned Value curve | ChatGPT-assisted chart generation, Python/Matplotlib | Plot cumulative planned value across six sprints from the cost baseline; keep contingency separate. | Reaches the $102,400 baseline by the end of Sprint 6 and excludes the $12,288 contingency reserve. [File: `images/planned_value.png`](images/planned_value.png) |
| 16. Stakeholder Power-Interest Grid | ChatGPT-assisted chart generation, Python/Matplotlib | Place the stakeholders in a Power-Interest Grid using the classifications in Section 10.1. | Shows how stakeholder influence and interest guide communication. [File: `images/stakeholder_power_interest_grid.png`](images/stakeholder_power_interest_grid.png) |

I used GitHub Copilot to help organize my repository, give the images more descriptive filenames, update their references in the SRS and structure the files for final submission.