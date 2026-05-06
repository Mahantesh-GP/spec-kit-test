---
description: "Task list for Title Policy Search feature implementation"
---

# Tasks: Title Policy Search

**Input**: Design documents from `specs/title-policy-search/`  
**Prerequisites**: plan.md (required), spec.md (required), research.md, data-model.md, contracts/ (all required before implementation)

**Tests**: xUnit + Shouldly tests are MANDATORY per constitution. Write tests first, ensure they fail before implementation.

**Organization**: Tasks grouped by user story with independent test gates. Each story can be implemented and tested independently using separate team members if needed.

## Format: `[ID] [P?] [Story] Description`

- **[P]**: Can run in parallel (different files/projects, no dependencies)
- **[Story]**: Which user story this task belongs to (US1, US2, US3)
- Include exact file paths per plan.md structure

## Path Conventions

Per plan.md three-project structure:
- **SpecKit.Api**: `SpecKit.Api/src/`, `SpecKit.Api/tests/`
- **SpecKit.Web**: `SpecKit.Web/src/`, `SpecKit.Web/tests/`
- **SpecKit.Tests**: `SpecKit.Tests/` (shared test infrastructure)

---

## Phase 1: Setup (Shared Infrastructure)

**Purpose**: Project initialization, dependency installation, structure creation

- [ ] T001 Create SpecKit.Api, SpecKit.Web, SpecKit.Tests projects (.NET 8 class libraries/console)
- [ ] T002 [P] Add NuGet dependencies to SpecKit.Api: `Azure.Search.Documents`, `Azure.AI.OpenAI` (v2.x), `Azure.Storage.Blobs`, `Microsoft.EntityFrameworkCore`, `Microsoft.EntityFrameworkCore.SqlServer`
- [ ] T003 [P] Add NuGet dependencies to SpecKit.Web: `Microsoft.AspNetCore.Components.Server`, reference to SpecKit.Api
- [ ] T004 [P] Add NuGet test dependencies to SpecKit.Tests: `xUnit`, `Shouldly`, `Moq`, `Azure.Storage.Blobs`, `Azure.Search.Documents`
- [ ] T005 Create project structure per plan.md (src/Domain, src/Application, src/Infrastructure, src/Controllers, etc.)
- [ ] T006 [P] Configure IDE/linting: .editorconfig, code analysis rules per C# 12 standards
- [ ] T007 Create `SpecKit.Api/Program.cs` with ASP.NET Core Blazor Server bootstrapping

---

## Phase 2: Foundational Infrastructure (Blocking Prerequisites)

**Purpose**: Core infrastructure MUST be complete before any user story implementation begins

**⚠️ CRITICAL**: No story work until Phase 2 checkpoint is reached.

### Configuration & Secrets

- [ ] T008 Implement `AzureKeyVaultConfiguration.cs` in `SpecKit.Api/src/Infrastructure/Configuration/` to load secrets from Azure Key Vault using `Azure.Identity`
- [ ] T009 Create `appsettings.json` (local dev) and `appsettings.Production.json` with Key Vault references (NO hardcoded secrets)
- [ ] T010 Create local test configuration for mocked Azure services (BlobStorageEmulator, mock Azure Search responses)

### Database & Authorization

- [ ] T011 Create `ReviewerDbContext.cs` in `SpecKit.Api/src/Infrastructure/Data/` with EF Core mappings for `Reviewer` entity (Id, Email, Role, CreatedAt, LastAccessAt)
- [ ] T012 Create `Reviewer.cs` domain entity in `SpecKit.Api/src/Domain/Entities/` with Role property (Reader, Reviewer, Admin)
- [ ] T013 Create initial EF Core migration `InitialCreate` in `SpecKit.Api/src/Infrastructure/Data/Migrations/`
- [ ] T014 Create `AuthorizationService.cs` in `SpecKit.Api/src/Domain/Services/` with `IsReviewerAuthorized(reviewerId, policyId)` method (throws if unauthorized)

### API & Search Clients

- [ ] T015 [P] Create `AzureSearchClient.cs` in `SpecKit.Api/src/Infrastructure/Azure/` with `SearchAsync(query, top)` method returning raw Azure SDK results
- [ ] T016 [P] Create `AzureOpenAIClient.cs` in `SpecKit.Api/src/Infrastructure/Azure/` with typed `GenerateSemanticUnderstanding(query)` method using Azure.AI.OpenAI v2.x (NO raw HTTP)
- [ ] T017 [P] Create `BlobStorageClient.cs` in `SpecKit.Api/src/Infrastructure/Azure/` with `GetSignedUrlAsync(policyId)` and `GetDocumentMetadataAsync(policyId)` methods
- [ ] T018 Create `PolicySearchService.cs` in `SpecKit.Api/src/Domain/Services/` (core business logic, orchestrates search clients and authorization; populated in US1-3)

### API Routing

- [ ] T019 Create `SearchController.cs` stub in `SpecKit.Api/src/Controllers/` (endpoints defined by user stories)
- [ ] T020 Configure dependency injection in `Program.cs` to register `AzureSearchClient`, `AzureOpenAIClient`, `BlobStorageClient`, `ReviewerDbContext`, `AuthorizationService`, `PolicySearchService`

### Blazor Server Setup

- [ ] T021 Create `PolicySearchPage.razor` stub in `SpecKit.Web/src/Components/Pages/` (routable, title="Policy Search")
- [ ] T022 Create `PolicySearchClient.cs` service in `SpecKit.Web/src/Services/` to call SpecKit.Api endpoints (handles HTTP errors, timeouts)
- [ ] T023 Configure `Program.cs` in SpecKit.Web to register `PolicySearchClient` and setup Blazor Server routing

**Checkpoint**: Foundation ready. All infrastructure, clients, and basic routing in place. ✅

---

## Phase 3: User Story 1 - Natural Language Policy Search (Priority: P1) 🎯 MVP

**Goal**: Reviewers can submit plain English queries and receive relevant policy document matches ranked by hybrid search relevance.

**Independent Test**: Submit a query (e.g., "policies for vacant land in Seattle") and verify the API returns a ranked list with PolicyId, Title, MatchedFields, Score per spec FR-001, FR-002, FR-003.

### Tests for User Story 1 (MANDATORY - xUnit + Shouldly)

> **Write these tests FIRST, ensure they FAIL before implementation**

- [ ] T024 [P] [US1] Unit test `PolicySearchServiceTests.cs` in `SpecKit.Tests/Unit/`: Test `SearchPoliciesAsync(query)` with mock Azure Search returning 3 documents, verify they are mapped correctly to SearchResult objects with Score, MatchedFields
- [ ] T025 [P] [US1] Unit test `AuthorizationServiceTests.cs` in `SpecKit.Tests/Unit/`: Test `IsReviewerAuthorized()` returns true for authorized reviewer, false for unauthorized
- [ ] T026 [US1] Integration test `SearchControllerTests.cs` in `SpecKit.Tests/Integration/`: Test POST `/api/search` with valid query and authorization header, verify 200 response with SearchResult[] payload
- [ ] T027 [US1] Integration test `AzureSearchIntegrationTests.cs` in `SpecKit.Tests/Integration/`: Test `SearchAsync(query, top)` against mock Azure Search, verify results include Score and MatchedFields

### Implementation for User Story 1

**Data Model**

- [ ] T028 [P] [US1] Create `SearchQuery.cs` DTO in `SpecKit.Api/src/Application/Queries/` with properties: `Text` (string), `Top` (int, default 10), `ReviewerId` (Guid)
- [ ] T029 [P] [US1] Create `SearchResult.cs` DTO in `SpecKit.Api/src/Application/Queries/` with properties: `PolicyId`, `Title`, `PolicyDate`, `Snippet` (initially empty for US1), `Score`, `MatchedFields[]`, `FullDocumentLink` (initially empty for US1)

**Service Implementation**

- [ ] T030 [US1] Implement `PolicySearchService.SearchPoliciesAsync(query, reviewerId, top)` in `SpecKit.Api/src/Domain/Services/PolicySearchService.cs`:
  - Call `AuthorizationService.IsReviewerAuthorized(reviewerId)`
  - Call `AzureSearchClient.SearchAsync(query, top)` with hybrid search (semantic + keyword)
  - Map Azure SDK results to `SearchResult[]` objects with Score, MatchedFields
  - Return sorted by Score descending

**API Endpoint**

- [ ] T031 [US1] Create POST endpoint `/api/search` in `SpecKit.Api/src/Controllers/SearchController.cs`:
  - Accept `SearchQuery` in body
  - Extract reviewer ID from auth token/context
  - Call `PolicySearchService.SearchPoliciesAsync()`
  - Return 200 with `SearchResult[]` or 401/403 on auth failure
  - Document endpoint in `specs/title-policy-search/contracts/search-request.json` and `search-response.json`

**UI Component**

- [ ] T032 [US1] Create `PolicySearchForm.razor` component in `SpecKit.Web/src/Components/`:
  - Text input for query
  - Submit button
  - Form validation (query not empty)
  - Loading state while awaiting response
  - Error display on API failure

- [ ] T033 [US1] Create `SearchResultsList.razor` component in `SpecKit.Web/src/Components/`:
  - Display `SearchResult[]` in list format
  - Show PolicyId, Title, PolicyDate, Score for each result
  - Render as rows (prepare for snippet display in US2)

- [ ] T034 [US1] Update `PolicySearchPage.razor` to compose `PolicySearchForm` and `SearchResultsList`, handle state management (query, results, loading, error)

**Integration**

- [ ] T035 [US1] Create `SearchPoliciesQueryHandler.cs` in `SpecKit.Api/src/Application/Handlers/` (CQRS pattern optional but OK for Clean Architecture)
- [ ] T036 [US1] Wire up `PolicySearchClient.SearchAsync(query)` in `SpecKit.Web/src/Services/PolicySearchClient.cs` to call POST `/api/search`
- [ ] T037 [US1] Add logging to `PolicySearchService.SearchPoliciesAsync()` and `SearchController` POST endpoint for audit trail

**Checkpoint**: User Story 1 complete and independently testable. Reviewers can search and see ranked results. ✅

---

## Phase 4: User Story 2 - Context Preview for Relevance (Priority: P2)

**Goal**: Each search result displays a relevant text snippet so reviewers can decide relevance without opening the full document.

**Independent Test**: Submit a query, verify each result includes a non-empty `Snippet` field with matched text excerpt or Azure-provided snippet.

### Tests for User Story 2 (MANDATORY - xUnit + Shouldly)

> **Write these tests FIRST, ensure they FAIL before implementation**

- [ ] T038 [P] [US2] Unit test `PolicySearchServiceTests.cs`: Test snippet extraction/generation for a result with matched text, verify Snippet is populated and contains relevant keywords
- [ ] T039 [P] [US2] Integration test: Verify Azure Search native snippets are returned in results and properly mapped to `SearchResult.Snippet`
- [ ] T040 [US2] UI test (Shouldly assertions in SpecKit.Web.Tests): Verify `PolicySnippetDisplay.razor` renders snippet with visual distinction from other fields

### Implementation for User Story 2

**Snippet Strategy**

- [ ] T041 [US2] Decide: Azure native snippets vs. API-side extraction. Document decision in `specs/title-policy-search/data-model.md`
  - If Azure native: Update `AzureSearchClient.SearchAsync()` to extract `@search.highlights` from results
  - If API-side: Create `SnippetExtractor.cs` in `SpecKit.Api/src/Domain/Services/` to extract relevant context from matched fields

- [ ] T042 [US2] Update `PolicySearchService.SearchPoliciesAsync()` to populate `SearchResult.Snippet` with extracted/highlighted text (limit to ~200 chars)

**UI Component**

- [ ] T043 [US2] Create `PolicySnippetDisplay.razor` in `SpecKit.Web/src/Components/`:
  - Display snippet text with optional highlighting/bold for matched keywords
  - Show "..." if truncated
  - Render as part of result list row (alongside Title, PolicyDate)

- [ ] T044 [US2] Update `SearchResultsList.razor` to use `PolicySnippetDisplay` component for each result

**API Contract Update**

- [ ] T045 [US2] Update `specs/title-policy-search/contracts/search-response.json` to show `Snippet` field populated in `SearchResult` objects

**Checkpoint**: User Stories 1 & 2 complete. Reviewers see search results with context snippets. ✅

---

## Phase 5: User Story 3 - Full Document Access (Priority: P3)

**Goal**: Each search result provides a secure, direct action to open or download the full policy document from Azure Blob Storage.

**Independent Test**: Click document access link on a result, verify full PDF opens or downloads securely without exposing storage credentials.

### Tests for User Story 3 (MANDATORY - xUnit + Shouldly)

> **Write these tests FIRST, ensure they FAIL before implementation**

- [ ] T046 [P] [US3] Unit test `BlobStorageClientTests.cs` in `SpecKit.Tests/Unit/`: Test `GetSignedUrlAsync(policyId)` returns a valid signed URL with expiration, verify it does NOT contain storage account key
- [ ] T047 [P] [US3] Integration test `AzureBlobIntegrationTests.cs`: Test signed URL generation against mock Blob Storage, verify URL is accessible and returns document metadata
- [ ] T048 [US3] Integration test `SearchControllerTests.cs`: Test GET `/api/documents/{policyId}/access` returns signed URL for authorized reviewer, 403 for unauthorized

### Implementation for User Story 3

**Document Access Service**

- [ ] T049 [US3] Create `GetPolicyDocumentQuery.cs` DTO in `SpecKit.Api/src/Application/Queries/` with properties: `PolicyId`, `ReviewerId`

- [ ] T050 [US3] Implement `BlobStorageClient.GetSignedUrlAsync(policyId, expiresIn)` in `SpecKit.Api/src/Infrastructure/Azure/BlobStorageClient.cs`:
  - Generate SAS URI with read-only permission, expiration (default 1 hour)
  - Return URI without exposing storage key
  - Handle missing document (throw)

- [ ] T051 [US3] Create `PolicySearchService.GetPolicyDocumentAccessAsync(policyId, reviewerId)` in `SpecKit.Api/src/Domain/Services/PolicySearchService.cs`:
  - Call `AuthorizationService.IsReviewerAuthorized(reviewerId, policyId)`
  - Call `BlobStorageClient.GetSignedUrlAsync(policyId)`
  - Return signed URL and document metadata (Title, Size, UploadDate)

**API Endpoint**

- [ ] T052 [US3] Create GET endpoint `/api/documents/{policyId}/access` in `SpecKit.Api/src/Controllers/SearchController.cs`:
  - Extract reviewer ID from auth context
  - Call `PolicySearchService.GetPolicyDocumentAccessAsync()`
  - Return 200 with `{ url, title, size }` or 403 on auth failure
  - Add logging for document access audit

**UI Integration**

- [ ] T053 [US3] Update `SearchResult.cs` DTO to populate `FullDocumentLink` field with `/documents/{policyId}/access` endpoint URL

- [ ] T054 [US3] Update `SearchResultsList.razor` to display "Open Document" button for each result:
  - Button calls `PolicySearchClient.GetDocumentAccessAsync(policyId)`
  - On success, opens signed URL in new tab or triggers download
  - Handle errors (404 if document deleted, 403 if unauthorized)

- [ ] T055 [US3] Create `PolicyDetailPage.razor` in `SpecKit.Web/src/Components/Pages/` (optional):
  - Route: `/policy/{policyId}`
  - Display document metadata and embed/link to full document
  - Show related search context (how this policy was found)

**Checkpoint**: All user stories complete. Reviewers can search, preview context, and access full documents securely. ✅

---

## Phase 6: Polish & Cross-Cutting Concerns

**Purpose**: Refinements, documentation, security hardening, performance validation

### Documentation

- [ ] T056 Generate `specs/title-policy-search/research.md` with Azure AI Search hybrid search integration patterns and decisions
- [ ] T057 Generate `specs/title-policy-search/data-model.md` with PolicyDocument, SearchResult, Reviewer entities and EF Core mappings
- [ ] T058 Generate `specs/title-policy-search/quickstart.md` with setup instructions, local testing with Azure Storage emulator, sample queries

### Testing & Quality

- [ ] T059 [P] Create unit test suite runner; ensure all xUnit tests pass (target: >80% code coverage for Domain and Application layers)
- [ ] T060 [P] Create integration test suite runner; execute against mock Azure services
- [ ] T061 Create performance benchmark test: Submit 100 queries, measure latency, verify <500ms p95 per SC-003
- [ ] T062 Create security audit test: Verify no API keys/secrets in logs, configuration, or response payloads
- [ ] T063 Validate authorization enforcement: Attempt unauthorized document access, verify 403 response

### Error Handling & Observability

- [ ] T064 [P] Add comprehensive error handling to `PolicySearchService`, `SearchController`, `BlobStorageClient` (catch Azure SDK exceptions, transform to meaningful HTTP responses)
- [ ] T065 [P] Add structured logging to all service layers (query execution, auth checks, Azure calls) using ILogger<>
- [ ] T066 Configure Application Insights integration (optional, if Azure monitoring enabled)

### API Documentation

- [ ] T067 Generate OpenAPI/Swagger contracts in `specs/title-policy-search/contracts/`:
  - `search-request.json` (POST /api/search)
  - `search-response.json` (SearchResult[])
  - `policy-document.json` (document access response)
- [ ] T068 Publish API documentation to SpecKit.Api project (e.g., Swagger UI at `/swagger`)

### Compliance & Constitution Validation

- [ ] T069 Validate no hardcoded secrets in source or config files (run compliance check)
- [ ] T070 Confirm all Azure SDK calls use v2.x for OpenAI and current for Search/Blobs (verify package versions)
- [ ] T071 Audit PR templates to ensure Constitution check is mandatory before merge
- [ ] T072 Verify xUnit + Shouldly test coverage for all critical paths (search, auth, document access)

### Cleanup & Handoff

- [ ] T073 Remove all placeholder/TODO comments from code; add inline documentation for complex logic
- [ ] T074 Run code formatter and linting; fix any violations
- [ ] T075 Execute full test suite (unit + integration); verify all tests pass
- [ ] T076 Create PR for feature branch → main with Constitution compliance checklist

---

## Dependencies & Execution Order

### Phase Dependencies

| Phase | Depends On | Reason |
|-------|-----------|--------|
| Setup (1) | None | Can start immediately |
| Foundational (2) | Setup | Infrastructure and clients must exist before stories |
| US1 (3) | Foundational | Core search logic depends on Azure clients + API routing |
| US2 (4) | US1 | Snippet display extends US1 results |
| US3 (5) | US1, US2 | Document access completes search-to-document flow |
| Polish (6) | US1, US2, US3 | All stories must be feature-complete before documentation |

### Parallel Opportunities

- **Phase 1 (Setup)**: All [P] tasks can run in parallel (different projects)
- **Phase 2 (Foundational)**: T015-T017 [P] Azure clients can run in parallel; T024-T027 tests can run in parallel
- **Phase 3 (US1)**: T028-T029 data models [P] can run in parallel; T024-T027 tests run before implementation
- **Phase 4 (US2)**: Once US1 checkpoint reached, US2 can run in parallel if second developer available
- **Phase 5 (US3)**: Once US1 checkpoint reached, US3 can run in parallel if third developer available
- **Phase 6 (Polish)**: T056-T057 documentation and T059-T062 tests can run in parallel once all stories complete

### Recommended Sequence (Single Developer)

1. Setup (Phase 1): ~1-2 hours
2. Foundational (Phase 2): ~4-6 hours
3. US1 Implementation (Phase 3): Tests first (~2 hours), then implementation (~3-4 hours)
4. US2 Implementation (Phase 4): Tests first (~1 hour), then implementation (~2 hours)
5. US3 Implementation (Phase 5): Tests first (~1 hour), then implementation (~2-3 hours)
6. Polish & Testing (Phase 6): ~3-4 hours

**Total Estimate**: ~18-22 hours

### Team-Based Parallel (3 Developers)

- **Dev 1**: Phase 1 + Phase 2 Foundational (8 hours)
- **Dev 2** (starts after Foundational): Phase 3 US1 (6 hours)
- **Dev 3** (starts after Foundational): Phase 4 US2 (3 hours), then Phase 5 US3 (3 hours)
- **All Devs** (final phase): Phase 6 Polish + validation (4 hours)

**Total Timeline**: ~12-14 hours elapsed time

---

## Success Criteria for Task Completion

Each task is complete when:

1. **Code**: Changes committed to feature branch with meaningful commit message
2. **Tests**: xUnit tests written first, fail initially, then pass after implementation (Red-Green-Refactor)
3. **Review**: PR created with Constitution compliance checklist (3-project boundary, SDK-first Azure, secrets via Key Vault, xUnit + Shouldly coverage)
4. **Validation**: All dependent tasks pass; no regressions in other user stories

**Final Gate**: All tasks in Phases 1-6 complete, all tests passing, PR approved, merged to main.
