# Identity Working Group Charter

**Status:** Last updated on 8 Dec 2026

## Purpose

The Identity Working Group advances adoption of the x402 protocol by defining how participants in an x402 transaction can identify the other parties and verify the identity information they need to transact.

Transactions need varying levels of identity assurance. The group will identify concrete needs, agree on minimum requirements, and develop interoperable approaches that keep x402 open and easy to adopt.

The group will also define the minimum contents of a record (Evidence) that lets a relying party who was not part of the transaction re-check an identity, authority or payment claim after the fact.

## Strategic Objectives

**Proposed goal:** Define the minimum identity evidence needed for x402 transactions, and define interoperable ways to request, present, and verify it.

1. **Set practical requirements:** Find and prioritize the use cases where missing identity information blocks adoption, creates risk, or limits functionality.
2. **Create shared understanding:** Define the roles and terms needed to implement those use cases.
3. **Enable interoperability:** Agree how identity information is requested, presented, and verified across implementations, reusing existing standards where practical.
4. **Guide implementation:** Publish guidance, specifications, and testable examples showing how to meet the requirements.
5. **Ensure cross-working group alignment:** Coordinate requirements, interfaces, and ownership with other x402 working groups and core protocol maintainers.

## Scope

### In Scope

- **Use cases and requirements:** Collate the identity needs of clients, resource servers, facilitators, agent operators, and other participants.
- **Recognition:** Define identifiers that let parties recognize each other across requests, sessions, and transactions.
- **Claims and verification:** Design how identity information is requested, presented, bound, and verified, including its source, validity, and verification status.
- **Links to authorization:** Define how identity binds to permissions and delegated authority.
- **Transaction evidence:** Specify the identity evidence needed at transaction time and after the fact, including timestamps, expiry, and revocation guidelines.
- **Implementation:** Create examples, tests, and proposed extensions for using identity within x402.
- **Security and privacy:** Identify threats and mitigations for the mechanisms under consideration.
- **Standards and policy developments:** Review relevant standards and published policy developments to inform technical requirements and design.

### Out of Scope

- Operating an identity provider, registry, certification service, or reputation network.
- Determining legal liability, regulatory obligations, or jurisdiction-specific compliance policies.
- Agent safety or model behavior unrelated to an agreed identity requirement.
- Endorsing, certifying, or favoring any specific issuer, identity provider, or vendor. Approaches are evaluated against agreed requirements on equal terms.

## Deliverables / Expected Outcomes

Deliverables will be maintained in the working group repository. Each active deliverable will have an owner, reviewers, a target date, and completion criteria. The phases below are initial targets from charter adoption and will be refined based on priorities and contributor capacity.

### 0 - 3 Months

- **Glossary:** Finalize essential terms and roles, updating them as use cases require.
- **Prioritized use cases:** Select initial use cases based on demonstrated need and relevance to x402.
- **Payment flows and requirements:** Map prioritized flows and document actors, current gaps, minimum identity information, security and privacy considerations, and acceptance criteria.
- **Standards and gap assessment:** Compare existing approaches against documented requirements and identify where guidance, profiles, or extensions are needed.
- **Policy scan:** Summarize relevant published guidance and anticipated policy developments, distinguishing existing guidance from proposals, to inform technical design.

### 3 - 6 Months

- **Implementation guidance:** Document how existing mechanisms can satisfy prioritized requirements, including limitations and trade-offs.
- **Draft profiles or extensions:** Propose specifications and schemas where the gap assessment demonstrates a need.
- **Test scenarios and examples:** Cover successful transactions, missing, invalid, or uncheckable evidence, expiry, revocation, and relevant abuse cases.
- **Implementation validation:** Work with independent contributors to test proposed approaches and document interoperability results.
- **Cross-working group review:** Resolve shared requirements and dependencies before advancing recommendations.

### 6+ Months

- **Validated recommendations:** Finalize guidance and specifications through the applicable review and approval processes, supported by implementation evidence.
- **Adoption and maintenance:** Track implementation feedback, resolve gaps, and maintain published artifacts.
- **Expanded use case coverage:** Apply validated approaches to additional prioritized use cases.
- **Roadmap review:** Reassess priorities based on adoption, unresolved needs, and developments in relevant standards.

## Working Model

### Guiding Principles

- **Use cases first:** Every technical proposal must address a defined problem and identify who benefits.
- **Proportionate requirements:** Require only the identity information necessary for the use case.

### Working Methods

- Use cases and proposals will be submitted through GitHub, describing the problem, affected participants, existing alternatives, and desired outcome.
- Priorities will reflect demonstrated need, relevance to x402, value relative to complexity, and available contributors. The group will begin with one primary use case and expand as capacity allows.
- Meetings will be held biweekly through the Foundation's public calendar. Agendas will identify decisions sought and supporting materials. Drafting and detailed review will take place asynchronously.
- GitHub will be the authoritative record for proposals, work status, and decisions. Each meeting will record decisions, unresolved questions, owners, and deadlines.
- Terminology discussions will focus on distinctions that affect active work.

### Operating Model

- **Decision-making:** Consensus-driven, with Chair, Co-Chair & TSC representative-led resolution. Document material objections. If consensus cannot be reached, a formal vote will be executed as per the x402 Technical Charter.
- **Work Tracking:** Use GitHub issues and the project board to track submissions, priorities, owners, and progress. Use pull requests to review deliverables and record approved changes.
- **Prioritization:** Require submissions to identify the problem, affected participants, existing alternatives, and desired outcome. Activate work when scope, ownership, and completion criteria are clear.
- **Primary Artifacts:** Maintain the glossary, use case backlog, payment flows, requirements, gap assessments, implementation guidance, proposed specifications, tests, and decision records in the repository.

## Member Roles

- **Participants (Read):** Anyone attending meetings or contributing asynchronously.
- **General Contributors (Triage):** Members focused on project management, issue organization, or those who contribute code and documents infrequently.
- **Core Contributors (Write Access):** Highly active members with a proven track record of substantive, ongoing contributions.
- **Maintainers/Approvers:** Experienced, highly trusted core members who are responsible for the quality, security, and strategic alignment of the working group's outputs.
- **Chairs/Co-Chairs:** Responsible for WG operations, facilitation, and external representation.

| Role | Persona | GH Access | Primary Responsibility |
| ----- | ----- | ----- | ----- |
| Participant | Attendees & async followers | Read (Basic access) | Join meetings, open issues, join discussions |
| General Contributor | Periodic contributors | Write | Organize boards, label issues, submit PRs via forks |
| Core Contributor | Active, ongoing contributors | Triage | Push branches directly, review PRs, build solutions |
| Maintainer | Code quality & repo leads | Maintain | Approve & merge PRs, manage releases & standards |
| Chair / Co-Chair | Group Leads | Admin | Group governance, roadmap, admin settings, permissions |
