# Day 3 — Intelligent Workflow Automation

**Target audience:** Business owners, entrepreneurs, founders and operations managers.  
**Duration:** TO BE CONFIRMED.

## Learning objectives

Participants will discover a repetitive process, map its trigger/actions/conditions and human decisions, identify safe opportunities for application connections or AI classification, design error handling and monitoring, and select meaningful performance measures. Project: lead-management workflow, designed and optionally prototyped.

## Prerequisites

No coding or automation-platform experience required. A simple enquiry process is useful. Use fictional data; implementation is optional and not needed to meet learning outcomes.

## Tools and accounts

Paper/process-map template; optional spreadsheet and approved workflow tool (such as n8n) for facilitator demonstration. Account, hosting and integrations are optional and may involve cost or technical setup. Verify current requirements. Never expose credentials/API keys or connect live customer systems during an unreviewed demo.

## Detailed teaching outline

1. Discover the current process: who does what, when, with which information and where delays/errors occur.
2. Draw a start trigger, actions, decisions/conditions, owner and end state. Note exceptions and manual handoffs.
3. Explain connections: a workflow tool passes data between applications using configured permissions; integration is not automatically safe or reliable.
4. Introduce AI only for a bounded task such as draft categorisation. Define allowed inputs, confidence/uncertainty route and human review.
5. Design failure handling: missing fields, duplicate enquiry, unavailable service, wrong classification, notification failure and retry/alert owner.
6. Set monitoring and least-privilege access; test with dummy records, log only what's needed and document who can pause the process.
7. Define time saved, response time, follow-up completion, process error rate and lead conversion; record baseline and measurement period.

## Step-by-step practical demonstration — facilitator

Draw the example: enquiry submitted → validate required fields → store mock record in spreadsheet/CRM → classify category (manual or AI suggestion) → notify responsible team member → human reviews and follows up → record outcome. Add conditions: missing contact/request goes to clarification; complaint/uncertain classification to human; duplicate is flagged. Simulate a notification failure and show an owner alert/manual fallback. Use only mock entries. If a workflow platform is available and approved, demonstrate with dummy data and pre-created test connections; do not display secrets or connect production accounts.

## Instructor explanation notes

Automation moves mistakes faster if the process is poorly designed. Start with process clarity, not tool selection. Keep a human accountable for customer-facing decisions and follow-up. Never promise fully autonomous operations. Explain that API keys, OAuth tokens and credentials are secrets, and setup/permissions require secure handling beyond this beginner lesson.

## Guided student exercise

**Participant-facing:** Map a fictional enquiry flow using trigger, action, condition, human owner and outcome. Add at least three failure cases and how a person is alerted. Identify one step that should remain human-reviewed. Do not connect real business systems.

## Independent student assignment

Design a lead-management automation from enquiry to outcome tracking. Include flow, data fields, AI role (if any), permissions/privacy note, human review, failure handling, monitoring plan and two KPIs. Optional prototype only with instructor approval and dummy data.

## Expected deliverables

Process map, exception paths, safeguards, monitoring and KPI definitions. A paper design fully meets the assignment.

## Assessment criteria

Clear process and trigger; sensible conditions; explicit owner/human review; useful failure handling; minimal data and safe access; measurable KPIs; realistic distinction between plan and tested implementation. See [assessment rubric](../facilitator-preparation/assessment-rubrics.md).

## Common beginner mistakes

Automating a process nobody understands; no exception path; connecting production before testing; sending AI output directly to customers; ignoring duplicate/missing records; exposing credentials; claiming time saved without a baseline.

## Further learning resources

[n8n documentation](https://docs.n8n.io/) — official setup, concepts and workflow guides; hosting and some integrations can require technical work or paid services. [n8n education](https://n8n.io/education/) — official learning starting point; access may vary. See [tools and platforms](../resources/tools-and-platforms.md) and [business learning resources](../resources/business-learning-resources.md).
