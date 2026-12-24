# APSkills — development run map

Updated: 2026-12-24
Author: Master ORCHESTRATOR (read-only)
Run map: apskills-development-00
Run objective: build an evidence-grounded, vendor-neutral Python tool that proposes reusable project-specific skills from selected historic development traces, with human-reviewed adoption. No automatic changes to AP, archives or consuming-project rules; no unapproved provider calls.
Run map authority: discovery-only

Run entry: 01 | apskills-ap-bootstrap | closed | depends on: none | handout: not-written | evidence: project main ef39010be0232f10ffab5af377ec311fc5ab5183 and Meta reconciliation e72f40daa496e2ec060d3ca7abb27db61afd62b9 independently verified, strict doctor PASS; closure furnished to Cooperator.
Run entry: 02 | apskills-meta-evidence-ingestion | closed | depends on: apskills-ap-bootstrap | handout: projects/apskills/00/02-apskills-meta-evidence-ingestion/00_handout.md | evidence: accepted public main b89c95c8a64018e94fa35245cfe4c84b22c523a5; fresh independent 04/01 PASS; Meta trace afb77737fccd7f391074c62eec353e11c4ae88db independently verified; closure 01_closure.md.
Run entry: 03 | apskills-skill-gap-analysis | provisional | depends on: apskills-meta-evidence-ingestion | handout: not-written | evidence: future capability to distinguish reusable skill gaps from defects, missing tests, tools, uncertainty and environment issues.
Run entry: 04 | apskills-skill-candidate-generation | provisional | depends on: apskills-skill-gap-analysis | handout: not-written | evidence: future generation of reviewable evidence-linked proposals into consuming project .apskills/ without activation.
Run entry: 05 | apskills-skill-effectiveness-evaluation | provisional | depends on: apskills-skill-candidate-generation | handout: not-written | evidence: future repeatable comparison of development outcomes with and without a proposed skill.

The ordering is advisory and not acceptance of a design. Future entries,
names and boundaries can change with Cooperator decisions and evidence.
Only the Master ORCHESTRATOR updates run status from the whole's
revalidation, selection and closure evidence. Whole 02 is closed by the temporary whole ORCHESTRATOR; Master resumes
read-only development-run scope. No next whole selected yet.
Before selecting whole 03, consider a bounded legacy evidence compatibility
whole: measured v1 coverage is limited (409 claimed outcomes of 1,069
exchanges; 660 missing). Whether to extend coverage first is a Cooperator
product decision, not a renumbering or pre-approved task.
No repository, implementation or Git authority is granted here.

Destination: projects/apskills/00/00_RUN_MAP.md in Meta.
Persister: Cooperator. Preserve existing records if any; reconcile rather
than overwrite a different existing map.
Classification: durable discovery-only record; consumer Master and
whole Orchestrators; discover at archive-sequence root.
Retention: update during the run, freeze when closed; retirement by
Cooperator under explicit archival lifecycle decision.
