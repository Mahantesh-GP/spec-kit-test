# Feature Specification: Title Policy Search

**Feature Branch**: `001-title-policy-search`  
**Created**: 2026-05-06  
**Status**: Draft  
**Input**: User description: "I want reviewers to be able to search through title insurance policy documents using plain English queries. Each result should show enough context to decide if the document is relevant, and let them access the full document."

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Natural language policy search (Priority: P1)
A reviewer wants to find title insurance policies by typing a plain English query, such as "policies for vacant land in Seattle" or "exceptions for easements recorded after 2020." The system returns relevant policy documents ranked by relevance.

**Why this priority**: search is the primary value for reviewers who need to locate policy details quickly across large document sets.  
**Independent Test**: Submit a plain English query and verify the returned documents contain relevant policy metadata and text snippets.

**Acceptance Scenarios**:
1. **Given** a reviewer enters a plain-English query, **when** they submit the search, **then** the API returns a ranked list of matching policy documents.  
2. **Given** matching documents are found, **when** results render, **then** each result shows a meaningful snippet of matched text plus title and metadata.

---

### User Story 2 - Context preview for relevance (Priority: P2)
A reviewer needs enough context to know whether a result is relevant without opening the entire document. The system shows a highlighted excerpt or summary of the matching policy text.

**Why this priority**: relevance preview reduces unnecessary document open actions and speeds review decisions.  
**Independent Test**: Search results must display at least one context-rich excerpt for each returned document.

**Acceptance Scenarios**:
1. **Given** a search result item, **when** it is displayed, **then** it includes a text snippet with the matched content highlighted or clearly indicated.  
2. **Given** multiple results, **when** the reviewer scans them, **then** they can identify the most likely relevant documents by context alone.

---

### User Story 3 - Full document access from search results (Priority: P3)
A reviewer wants to inspect the full title insurance policy after verifying relevance. Each result must provide a clear action to open or download the complete policy document.

**Why this priority**: search is only valuable if reviewers can access the full document for final validation.  
**Independent Test**: Verify the result item includes a working access path to the full policy document.

**Acceptance Scenarios**:
1. **Given** a search result, **when** the reviewer clicks the document action, **then** the full policy document opens or downloads.  
2. **Given** the full document is accessed, **when** the reviewer views it, **then** the document content matches the selected result.

---

### Edge Cases
- What happens when the query returns no results? Provide helpful suggestions or ask the reviewer to rephrase.  
- How does the system handle queries that mention dates, exceptions, or legal terms not in the indexed metadata?  
- How are duplicate or near-duplicate policy documents ranked and shown to avoid confusion?

## Requirements *(mandatory)*

### Functional Requirements
- **FR-001**: System MUST accept plain-English queries and use them to match title insurance policy documents.  
- **FR-002**: Search MUST use the Azure AI Search hybrid search index to combine semantic and keyword relevance for policy documents.  
- **FR-003**: Each result MUST include document title, policy number or identifier, date, and a relevant text snippet or excerpt.  
- **FR-004**: Search results MUST include a clear link or action to access the full policy document.  
- **FR-005**: The API MUST only return policy documents for which the reviewer is authorized to view metadata and content.  
- **FR-006**: The search endpoint MUST be documented and testable through the API contract in `SpecKit.Api`.

*Example of marking unclear requirements:*
- **FR-007**: Search MAY support preview highlighting in the UI if the index supports matched text snippets.

### Key Entities *(include if feature involves data)*
- **PolicyDocument**: Title insurance policy record with metadata such as `PolicyId`, `Title`, `InsuredName`, `EffectiveDate`, `Status`, `DocumentUrl`, `Content`, and indexed text segments.  
- **SearchResult**: Returned result item with `PolicyId`, `Title`, `PolicyDate`, `Snippet`, `Score`, `MatchedFields`, and `FullDocumentLink`.  
- **SearchQuery**: Plain-English query text submitted by the reviewer, optionally with query filters such as `location`, `policy type`, or `date range`.

## Success Criteria *(mandatory)*

### Measurable Outcomes
- **SC-001**: Reviewers can submit a plain English query and receive relevant policy document matches in the top 5 results for at least 80% of representative queries.  
- **SC-002**: Each displayed result includes a context snippet and a direct access path to the full policy document.  
- **SC-003**: Search latency stays within 500ms for typical queries against a production-like policy index.  
- **SC-004**: Implementation uses Azure AI Search hybrid search and no unsupported direct OpenAI HTTP calls in the Azure AI path.

## Assumptions
- Policy documents are PDF files stored in Azure Blob Storage and already ingested into an Azure AI Search hybrid-search index with both metadata and text content.  
- Metadata fields include all standard title insurance fields such as PolicyId, Title, InsuredName, EffectiveDate, Status, DocumentUrl, and indexed text segments.  
- Reviewer authorization is determined by user role and enforced by the API before returning search results.  
- Full document access is implemented as a secure viewer or a signed download URL from Azure Blob Storage.  
- The Web UI is a Blazor Server page displaying search results in a list view with snippets and access links, calling the API for search and result rendering.
