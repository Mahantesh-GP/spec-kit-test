<!--
Version change: initial constitution created 0.0.0 → 1.0.0
Modified principles: added full project and infrastructure governance for .NET 8, Azure AI Search hybrid search, Azure OpenAI, secrets, and test discipline
Added sections: Architecture constraints, Development workflow
Removed sections: none
Templates requiring updates: ⚠ pending review .specify/templates/spec-template.md, .spec/speckit.constitution "Create a constitution for a .NET 8 Blazor Server application using Azure AI Search (hybrid-search index) and Azure OpenAI. Rules: Azure.AI.OpenAI SDK v2.x only — no raw HttpClient to OpenAI. Max 3 projects: API, Blazor, Tests. xUnit + Shouldly for all tests. Clean Architecture. No unnecessary abstractions. All secrets via Azure Key Vault references, never hardcoded."ify/templates/plan-template.md, .specify/templates/tasks-template.md/speckit.constitution "Create a constitution for a .NET 8 Blazor Server application using Azure AI Search (hybrid-search index) and Azure OpenAI. Rules: Azure.AI.OpenAI SDK v2.x only — no raw HttpClient to OpenAI. Max 3 projects: API, Blazor, Tests. xUnit + Shouldly for all tests. Clean Architecture. No unnecessary abstractions. All secrets via Azure Key Vault references, never hardcoded."V
Follow-up TODOs: none
-->

# Spec-kit Constitution

## Core Principles

### I. Purposeful 3-Project Solution
The solution MUST remain limited to three primary projects: `SpecKit.Api`, `SpecKit.Web`, and `SpecKit.Tests`. Each project MUST have a clearly scoped responsibility: API for service orchestration and data integration, Web for Blazor Server UI and user experience, Tests for xUnit + Shouldly coverage. No fourth utility or feature project is allowed unless there is an unavoidable cross-cutting requirement that cannot be kept inside these three boundaries.

### II. Clean Architecture with Explicit API Ownership
The API project is the application boundary and MUST contain the domain model, application orchestration, and the Azure AI Search / Azure OpenAI integration surface. The Web project may reference the API for shared contracts but MUST NOT host core business logic or AI orchestration. The Tests project MUST validate the API and Web boundaries using integration and unit tests while keeping production code free of test-only dependencies.

### III. SDK-First Azure AI Integration
All Azure AI calls MUST use Azure SDKs only. For OpenAI, use `Azure.AI.OpenAI` v2.x exclusively. For search and indexing, use Azure AI Search / Azure.Search.Documents hybrid search capabilities. Direct HTTP calls to OpenAI endpoints, custom raw `HttpClient` wrappers, or any OpenAI SDK versions outside Azure SDK v2.x are prohibited.

### IV. Secrets via Azure Key Vault References Only
No secrets, credentials, or endpoint keys MAY be hardcoded or stored in source control. All runtime secrets MUST be sourced via Azure Key Vault references or the Azure configuration provider when deployed. Local developer execution MUST support managed identity / developer authentication flows without embedding secrets in `appsettings.json`.

### V. Test Discipline and Minimal Abstraction
All features MUST be backed by automated tests in `SpecKit.Tests` using xUnit and Shouldly. Test-first thinking is the default: define tests for new behavior before implementing it. Abstractions are only allowed when they reduce duplication and improve clarity, not to satisfy generic layering patterns. Keep interfaces and pipelines narrow, purposeful, and aligned with observable behavior.

## Architecture & Infrastructure Constraints
The system is a .NET 8 Blazor Server application with an Azure-hosted API layer and an Azure AI Search hybrid index. The architecture MUST be structured as:

- `SpecKit.Web` — Blazor Server UI, hosted on ASP.NET Core, responsible only for presentation, navigation, and user interaction.
- `SpecKit.Api` — ASP.NET Core service for search orchestration, OpenAI prompt handling, and hybrid search integration. This project is the single source of truth for AI and search workflows.
- `SpecKit.Tests` — xUnit + Shouldly tests covering domain, application orchestration, search integration contracts, and UI behavior where feasible.

The hybrid search index MUST be modeled and consumed in the API project. Search index schema, document projection, and reranking/prompting must be explicit and testable. AI request composition MUST use typed request models and Azure SDK clients.

Secrets and configuration MUST use Azure Key Vault references and managed identity patterns. The application configuration model MUST be strongly typed and should only resolve secret values through Azure configuration providers or the Azure.Identity credential flow.

## Development Workflow and Quality Gates
Code changes MUST flow through PRs with explicit constitution compliance checks. Every PR MUST document how it preserves the three-project boundary and the SDK-first Azure AI requirements. Reviewers MUST verify:

- xUnit + Shouldly tests exist for any new behavior or integration point.
- No raw OpenAI HTTP calls or unsupported SDK packages are added.
- No secrets or keys are introduced in source files or static config.
- The Web project remains focused on UI and does not absorb API orchestration logic.

Feature implementation MUST start with a narrow, testable slice of behavior. If a cross-project abstraction becomes necessary, it MUST be justified in the PR description and limited to a single well-defined interface.

## Governance
The constitution is the primary source of architectural policy for this solution. Any change that affects the project structure, Azure integration rules, or secret handling MUST be documented in the constitution before implementation.

- Amendments require a PR with a clearly stated rationale, an updated constitution section, and regression tests for any newly introduced rule.
- Major changes to project boundaries or Azure SDK policy require a version bump according to semantic versioning.
- Minor refinements to wording, guidance, or workflow MAY be applied with a patch version.
- Reviews MUST confirm that new code follows the constitution and that tests validate compliance for critical infrastructure decisions.

**Version**: 1.0.0 | **Ratified**: 2026-05-06 | **Last Amended**: 2026-05-06
