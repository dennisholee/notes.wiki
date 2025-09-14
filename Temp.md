Below is a concise guideline for identifying Bounded Contexts, Aggregates, and Microservices for a Customer Data Mastering Service in commercial and retail banking, with **table examples** to support the analysis of **Process APIs** (e.g., "OnboardCustomerProcess", "ManageRelationshipProcess") and **System APIs** (e.g., "PartyAPI", "ContactPointAPI", "RelationshipAPI") for **Party**, **Relationship**, and **Contact Point** entities. The tables structure the analysis process, and the guideline explains how to use them.

### Concise Guideline
1. **Analyze APIs**:
   - Collect Process and System APIs, documenting their purpose, endpoints, and dependencies.
   - Use **Table 1: API Inventory** to list APIs and group by domain concepts (e.g., customer identity vs. relationships).
2. **Identify Bounded Contexts**:
   - Group APIs by shared language/model and independent evolution using **Table 2: Bounded Context Analysis**.
   - Process APIs may span contexts; System APIs typically align with one.
3. **Identify Aggregates**:
   - Identify root entities and consistency boundaries within contexts using **Table 3: Aggregate Analysis**.
   - Link Process APIs to Aggregates: They orchestrate operations (e.g., "OnboardCustomerProcess" ensures Party+ContactPoint consistency).
4. **Map to Microservices**:
   - Align bounded contexts to microservices using **Table 4: Microservice Mapping**.
   - Process APIs act as orchestrators, often residing in the microservice managing the primary Aggregate.
5. **Validate**:
   - Confirm with stakeholders, avoid anti-patterns (e.g., blurred contexts), and refine using table insights.

### Table Examples for Analysis
#### Table 1: API Inventory
Lists APIs, their type, purpose, entities, and dependencies to identify domain groupings.

| API Name                  | Type         | Purpose                              | Entities Involved         | Dependencies                     | Domain Grouping         |
|---------------------------|--------------|--------------------------------------|---------------------------|----------------------------------|-------------------------|
| OnboardCustomerProcess    | Process      | Orchestrates customer creation       | Party, ContactPoint       | PartyAPI, ContactPointAPI        | Customer Management     |
| ManageRelationshipProcess | Process      | Manages relationships (e.g., joint accounts) | Relationship, Party | RelationshipAPI, PartyAPI        | Relationship Management |
| PartyAPI                  | System       | CRUD for Party data                  | Party                     | None                             | Customer Management     |
| ContactPointAPI           | System       | CRUD for ContactPoint data           | ContactPoint              | PartyAPI (references Party ID)   | Customer Management     |
| RelationshipAPI           | System       | CRUD for Relationship data           | Relationship              | PartyAPI (references Party IDs)  | Relationship Management |

**Usage**: Group APIs by "Domain Grouping" to spot potential bounded contexts (e.g., Customer Management vs. Relationship Management).

#### Table 2: Bounded Context Analysis
Evaluates API groups for shared language and independence to confirm bounded contexts.

| API Group                | Shared Language/Model                     | Independent Evolution? | Bounded Context           |
|--------------------------|-------------------------------------------|------------------------|---------------------------|
| OnboardCustomerProcess, PartyAPI, ContactPointAPI | "Customer", "ID", "Email", "Address" (identity focus) | Yes (customer data changes don’t affect relationships) | Customer Management       |
| ManageRelationshipProcess, RelationshipAPI | "Relationship", "Joint Account", "Partnership" (connection focus) | Yes (relationships evolve separately) | Relationship Management   |

**Usage**: Confirm bounded contexts where APIs share a model and can evolve independently. Note Process APIs (e.g., "OnboardCustomerProcess") may link to multiple System APIs but align with one context.

#### Table 3: Aggregate Analysis
Identifies Aggregates within contexts, their root entities, consistency needs, and Process API linkage.

| Bounded Context          | Entity Group             | Root Entity | Child Entities | Consistency Rule                          | Process API Linkage                          |
|--------------------------|--------------------------|-------------|----------------|-------------------------------------------|----------------------------------------------|
| Customer Management      | Party, ContactPoint      | Party       | ContactPoint   | Atomic updates (e.g., Party creation includes ContactPoint) | OnboardCustomerProcess: Orchestrates PartyAPI, ContactPointAPI to create Party+ContactPoint |
| Relationship Management  | Relationship, Party (ref) | Relationship | None (references Party IDs) | Updates independent of Party data         | ManageRelationshipProcess: Orchestrates RelationshipAPI, validates Party IDs via PartyAPI |

**Usage**: Define Aggregates by identifying root entities and consistency boundaries. Link Process APIs to Aggregates they orchestrate (e.g., "OnboardCustomerProcess" ensures Party Aggregate consistency).

#### Table 4: Microservice Mapping
Maps bounded contexts and Aggregates to microservices, including Process API roles.

| Bounded Context          | Aggregates             | APIs Involved                          | Microservice                     | Process API Role                              |
|--------------------------|------------------------|----------------------------------------|----------------------------------|-----------------------------------------------|
| Customer Management      | Party Aggregate        | PartyAPI, ContactPointAPI, OnboardCustomerProcess | Customer Management Microservice | OnboardCustomerProcess: Orchestrates Party Aggregate operations |
| Relationship Management  | Relationship Aggregate | RelationshipAPI, ManageRelationshipProcess | Relationship Management Microservice | ManageRelationshipProcess: Orchestrates Relationship Aggregate operations |

**Usage**: Assign each bounded context to a microservice. Process APIs reside in the microservice managing their primary Aggregate, orchestrating operations via System APIs.

### Decision Tree Application
- **Root: Analyze APIs** (Table 1).
  - **Q1: Shared domain language?** Yes (Table 2: Customer Management, Relationship Management).
    - **Q2: Independent evolution?** Yes (Table 2).
      - **Q3: Atomic consistency?** Yes (Table 3: Party Aggregate, Relationship Aggregate).
        - **Link**: Process APIs orchestrate Aggregates (Table 3: "OnboardCustomerProcess" for Party, "ManageRelationshipProcess" for Relationship).
        - **Q4: Too complex?** No.
      - **Q5: Deployable unit?** Yes (Table 4: Two microservices).
      - **Q6: Multiple Process APIs?** No (Table 4).
    - **Q7: Cross-API dependencies?** Yes (Process APIs call both contexts, Table 1) → Use orchestration.

### Explanation of Aggregate-Process API Linkage
- **Process APIs as Orchestrators**: Process APIs (e.g., "OnboardCustomerProcess") coordinate Aggregate operations by calling System APIs (e.g., "PartyAPI", "ContactPointAPI") to enforce business rules and consistency (e.g., ensuring Party and ContactPoint are created together).
- **Example**: In retail banking, "OnboardCustomerProcess" validates and commits a Party Aggregate by calling "PartyAPI" (create Party) and "ContactPointAPI" (add email/address). In commercial banking, "ManageRelationshipProcess" updates a Relationship Aggregate via "RelationshipAPI" and validates Party IDs via "PartyAPI".
- **Consistency**: Process APIs ensure Aggregate boundaries are respected (e.g., atomic updates for Party+ContactPoint). Cross-Aggregate interactions (e.g., Relationship referencing Party) use references or events to avoid tight coupling.

**Example Output**:
- **Bounded Contexts**: Customer Management, Relationship Management.
- **Aggregates**: Party Aggregate (Party+ContactPoint), Relationship Aggregate (Relationship).
- **Microservices**: Customer Management Microservice (Party Aggregate, "OnboardCustomerProcess"), Relationship Management Microservice (Relationship Aggregate, "ManageRelationshipProcess").

**Table-Driven Example**:
- From Table 1: "OnboardCustomerProcess" links to "PartyAPI" and "ContactPointAPI" → Customer Management (Table 2).
- From Table 3: Party Aggregate requires atomic updates, orchestrated by "OnboardCustomerProcess".
- From Table 4: Maps to Customer Management Microservice, with "OnboardCustomerProcess" as the orchestrator.

These tables structure the analysis, making it repeatable and clear for stakeholders in commercial and retail banking.