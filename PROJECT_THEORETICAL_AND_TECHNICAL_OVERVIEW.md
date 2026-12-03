# AGDA Search Tool: Theoretical and Technical Overview

## 1. Project purpose

The AGDA Search Tool is a specialized retrieval system for finding declarations in an Agda codebase from complete or partial type signatures. It is intended for situations where a developer knows the type or logical shape of a function but may not know its name or exact spelling.

Unlike ordinary text search, the system interprets selected parts of an Agda signature structurally. It recognizes variables, operators or type constructors, numeric literals, binders, arrows, and some equivalent notations. Search results retain source-location information so that a matching declaration can be opened directly in an editor.

The current implementation targets literate Agda written in LaTeX style and uses PostgreSQL for both the signature index and recent-query history. It consists of an offline indexing stage and an interactive web search stage.

## 2. Theoretical foundation

### 2.1 Why search by type?

Agda is a dependently typed language. A declaration's type can describe not only its input and output data but also logical propositions, invariants, indices, and relationships between values. Under the propositions-as-types interpretation, searching for a type is therefore similar to searching for a proof, construction, or program with a desired logical property.

For example, two declarations can be useful for the same purpose even when their function names and bound-variable names differ. A plain text index does not capture that relationship. This project addresses part of that problem by matching normalized token sequences and treating indexed variables as renameable placeholders.

This is a lightweight form of type-directed search. It does not invoke Agda's type checker, perform proof search, or establish definitional equality. Instead, it uses syntactic metadata and controlled equivalences to approximate structural similarity efficiently enough for interactive use.

### 2.2 Signature model

An indexed declaration is represented by the following conceptual data:

- its function name and original signature;
- its source identity and source line;
- top-level input segments and final output segment;
- tokens classified as variables, operators or constructors, and numbers;
- an annotated form of the signature;
- a shallow, arrow-separated trace of the signature.

Top-level arrows divide a signature into inputs and output only when the arrow is not nested inside brackets. This preserves binder groups and nested function types as single segments. The resulting model is deliberately shallow: it captures useful surface structure without constructing a complete Agda abstract syntax tree.

### 2.3 Token classification

The indexer uses lexical heuristics rather than compiler-resolved names:

- explicitly declared variables and binder-introduced names are variables;
- decimal tokens are numbers;
- capitalized identifiers and tokens containing symbolic characters are generally treated as operators or constructors;
- remaining identifiers are generally treated as variables.

This classification enables variable-renaming matches while keeping important constants fixed. It is an approximation because the role of an Agda name ultimately depends on scope, imports, mixfix syntax, and type checking.

### 2.4 Normalization and equivalence

Before matching, the system reduces several forms of superficial notation difference:

- supported ASCII arrows are converted to the Unicode arrow form;
- explicit, implicit, and instance-style brackets are mapped to a common bracket representation;
- selected written and stylized forms of the digits zero through nine are canonicalized;
- supported `suc` and `succ` expressions are reduced to numeric form;
- the two sides of an equality are placed in a deterministic order, making simple equality queries insensitive to side order;
- if a query omits binder type annotations, corresponding colon sections may be omitted from the indexed signature during comparison.

These transformations define the project's practical notion of equivalence. They are search conveniences, not claims of full semantic equivalence in Agda.

### 2.5 Variable unification

When a candidate token is classified as a variable, the matcher can associate it with a query token. The association must remain consistent throughout the compared region, and two different query tokens cannot map to the same candidate variable.

Conceptually, the matcher builds an injective substitution:

`query token -> indexed variable`

This gives the search limited alpha-renaming awareness. For example, the names used for bound values can differ while the surrounding signature structure remains the same. The mechanism is token-based and should not be confused with higher-order unification or dependent-type unification.

### 2.6 Search modes

#### Strict mode

Strict mode first reduces the candidate set through overlap with indexed operator and number metadata. It then attempts a normalized structural alignment. Shared operators act as anchors, tokens around an anchor must align, and variable substitutions must remain consistent. Signatures without classified operators use a prefix-oriented comparison.

The result is stricter than a general subsequence search, although it is not simply byte-for-byte or literal substring matching.

#### Loose mode

Loose mode examines the indexed collection and slides the normalized query over each candidate token sequence. A result is accepted when a contiguous window satisfies constant equality, bracket compatibility, numeric equivalence, and consistent variable substitution.

Loose mode is more useful when the desired fragment occurs inside a larger signature. Its broader scan also makes it more computationally expensive as the index grows.

### 2.7 Relevance ranking

Both modes rank accepted candidates with the same heuristic score. In simplified form:

`score = 2 * positional_similarity + significant_token_overlap - 0.6 * length_difference`

The components reward tokens that occur in the same positions, reward shared non-structural tokens, and penalize candidates whose normalized token count differs from the query. Results are returned in descending score order.

This score is a deterministic ranking heuristic, not a probability or formal measure of type equivalence. It does not currently use usage frequency, edit distance, module context, or learned relevance.

## 3. Technical design

### 3.1 End-to-end data flow

The system follows this lifecycle:

1. Literate Agda documents are scanned and LaTeX code blocks are extracted.
2. Comments are removed and eligible type declarations are identified.
3. Each signature is normalized, classified, annotated, split into input/output metadata, and associated with a source line.
4. New indexed records are inserted into PostgreSQL with exact-duplicate protection.
5. The browser sends a query and selected search mode to the Flask service.
6. The selected strategy retrieves candidates, performs matching, computes relevance scores, and returns ranked results.
7. The interface presents source path, declaration name, and signature, with a deep link to the corresponding editor location.

Index construction and interactive retrieval are intentionally separated. Search reads precomputed lexical metadata rather than reparsing the Agda project for every request.

### 3.2 Extraction and indexing

The extractor recursively considers `.lagda` documents and reads only content enclosed in LaTeX-style Agda code blocks. It identifies global variable declarations and parameters declared in selected data, record, and module forms. A declaration is indexed only when it has a single-line `name : signature` form and contains an arrow.

For every accepted declaration, indexing computes:

- a project-relative source path and one-based line number;
- the original signature and normalized arrow form used for analysis;
- top-level inputs and output;
- variable, operator, and number sets;
- inline annotations and a shallow signature trace.

Database insertion is idempotent for the same source path, function name, and signature. An exact conflict is ignored rather than updated. Repeating an index operation therefore avoids duplicate rows, but it also does not refresh metadata such as the source line for an unchanged signature. Existing records are not automatically deleted when source declarations are renamed, changed, or removed.

### 3.3 Persistence model

PostgreSQL stores two categories of state.

The signature index stores source identity, the original signature, input/output metadata, token classifications, annotations, trace data, and line information. Array columns support overlap checks for strict-mode candidate selection.

Search history stores each distinct query once with its most recent timestamp. Repeating a query updates that timestamp, producing a recency-ordered history rather than a complete event log.

Database access uses parameterized values for user-supplied query data. Connections are short-lived and opened around individual operations; there is currently no explicit application-level connection pool. Signature-index creation belongs to the indexing lifecycle, whereas history-table creation occurs when the web application is initialized. Consequently, web application startup requires an immediately reachable database, while successful search additionally assumes that indexing has already created the signature table.

### 3.4 Backend service

The backend is a Flask application with two HTTP GET interfaces:

- search accepts a query and a mode, writes or refreshes that query in history, executes the selected strategy, and returns ranked JSON results;
- history returns recent distinct queries ordered by their latest use.

An unknown mode falls back to strict search. Search responses include the relative source path, derived absolute path, function name, raw and annotated signatures, relevance score, and line number. The history write happens before matching, so a query can appear in history even when matching later fails. Internal search failures are logged and returned as a generic server error.

The strategy abstraction separates mode selection from the web layer. Both strategies share normalization and scoring utilities but implement different candidate-enumeration and alignment policies.

### 3.5 Browser interface

The client is a single-page React application using Ant Design components. It maintains the active query, search mode, loading state, result set, pagination state, and history-panel state.

The search input provides an Agda-oriented symbol palette and converts a subset of typed backslash mnemonics into Unicode symbols. The palette itself exposes the complete configured symbol-value list. Changing the search mode reruns a non-empty query immediately. Results are displayed in a client-paginated table, while selecting a historical query reruns it in the current mode. Failed searches are written to the browser console and represented in the interface as an empty result set rather than a user-visible error message.

Source links use the VS Code URI scheme and include the indexed line number. This is convenient for a local development workflow but assumes that the browser is allowed to open VS Code and that the backend's absolute source path is meaningful on the user's machine.

### 3.6 Technology choices

The implementation uses:

- Python 3.9 or newer for extraction and backend logic;
- Flask for the HTTP service;
- psycopg2 for PostgreSQL access;
- PostgreSQL arrays, uniqueness constraints, and timestamp ordering for indexed metadata and history;
- React 19 for the interactive client;
- Ant Design for the search controls, table, mode selector, and history drawer;
- React Router for client-side page routing.

These choices favor a small, understandable application with a relational index and a responsive browser interface.

## 4. Behavioral boundaries and limitations

### 4.1 Parsing scope

The indexer is regex- and token-based, not parser- or compiler-based. Consequently:

- only LaTeX-style literate Agda code blocks are considered;
- plain `.agda` sources and other literate formats are not indexed;
- signatures must be on one logical line and must contain an arrow;
- declarations without arrows, multiline types, advanced syntax, and some nested constructs can be missed;
- lexical token classification can confuse variables, constructors, modules, and operators;
- reported line lookup is name-based and may be ambiguous for repeated names.

### 4.2 Search semantics

Matching operates on tokens and selected normalizations rather than Agda elaboration. It does not account for implicit argument inference, universe constraints, module qualification, imported aliases, reduction, type synonyms, instance resolution, or definitional equality. Equality-side normalization is a syntactic convenience and does not generalize to arbitrary commutative operators.

Strict-mode database prefiltering can exclude structurally relevant candidates when token classification differs from the query. Loose mode avoids that prefilter but scans all indexed signatures in application code, so its latency grows approximately linearly with index size.

### 4.3 Index consistency

Duplicate insertion is prevented, but the index is append-oriented. Re-indexing does not reconcile deletions or remove older forms of changed declarations. If an unchanged declaration moves to another line, its existing row conflicts with the uniqueness constraint and is left untouched, so its line number remains stale even after another indexing pass. Refreshing this metadata currently requires replacing the old record rather than relying on the existing conflict behavior.

### 4.4 Service and interface constraints

The service currently has no authentication or authorization layer and exposes local absolute paths in search results. Search is implemented as a GET request even though it mutates query history. The search result set is not paginated at the service level; browser pagination occurs only after all matches have been received. Query values and history limits have minimal validation. In particular, direct callers can submit an empty query or a malformed limit, and unsupported numeric-successor syntax can surface as a generic server error. The development server is also configured with debugging enabled.

The interface prevents an empty query through its normal search interaction, but this protection is not enforced by the service. It displays the original signature rather than the stored annotated signature, and it does not display the returned relevance score. Some persisted metadata, including the shallow trace and split input/output values, is reserved for future use. A local-history utility also exists independently of the database-backed history but is not part of the active interaction flow.

### 4.5 Verification status

The project currently contains no dedicated automated test suite for extraction, normalization, matching, ranking, API behavior, or interface interactions. Because the search behavior depends on many syntax edge cases, regression tests would be especially valuable before expanding the supported Agda grammar.

## 5. Natural directions for further development

The current design can evolve incrementally in several ways:

- replace regex extraction with Agda-generated or parser-derived syntax information;
- support plain Agda and additional literate formats;
- reconcile the index transactionally and update exact conflicts so removed, changed, or relocated declarations do not leave stale records;
- move more loose-search filtering into PostgreSQL or a dedicated search index;
- make ranking variable-aware and incorporate module context or exactness tiers;
- expose why a result matched, including normalized tokens and variable substitutions;
- add service-side pagination, validation, connection pooling, and production-safe configuration;
- introduce authentication or path-redaction where the service is not strictly local;
- build a corpus of real signatures and automated tests for extraction and search equivalences.

The central design tradeoff is between semantic precision and lightweight retrieval. The present implementation deliberately chooses a shallow, explainable model. Its strongest future version would retain that interactive simplicity while deriving metadata from Agda-aware tooling and making match quality measurable through tests and representative search cases.
