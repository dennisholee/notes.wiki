### Architecture Overview: Automated Legacy Knowledge Extraction & Semantic Mapping

This architecture implements a **RAG (Retrieval-Augmented Generation) pipeline** designed to reverse-engineer legacy COBOL systems into a machine-readable Semantic Model. It automates the transformation of procedural code into domain taxonomies, storing them in a version-controlled Wiki and a Vector Database to enable AI-driven analysis, cross-system reconciliation, and requirement validation.

---

### Step-by-Step Technical Narrative

**1. Ingestion & Static Analysis**
*   **Input:** Raw COBOL Modules are ingested.
*   **Process:** An automated analyzer performs static code analysis to trace data flow and variable usage.
*   **Output:** Raw data flow maps.

**2. Taxonomy Generation & Consolidation**
*   **Module Level:** The system generates a **Module Domain Model Taxonomy** and persists it as a structured document in a **Wiki Repository (GitHub)**.
*   **Application Level:** Individual module taxonomies are consolidated into an **Application Domain Model Taxonomy**, also stored in the Wiki. This creates a hierarchical view of the system's data entities.

**3. Semantic Specification & Vectorization**
*   **Transformation:** The consolidated taxonomy is converted into a formal **Semantic Model Specification** (likely JSON-LD or RDF).
*   **Indexing:** This specification is ingested into a **Vector DB** via an **AI Platform**, creating vector embeddings for semantic search capabilities.

**4. Consumption & Reconciliation**
*   **AI Interaction:** Users interact via **Water UI**, which queries the **AI Platform**. The platform retrieves context from the **Vector DB** (RAG) to answer queries about the legacy system.
*   **Cross-System Reconciliation:** The generated Semantic Model is compared against the **CDMS (Common Data Model Service) Semantic Model Specification**. This step identifies discrepancies between the legacy app and the enterprise standard.
*   **Requirement Enrichment:** New **Requirements** are analyzed against the stored knowledge base. The system validates requirements against actual legacy logic ("Analyze and Enrich Requirements") to prevent regression or logic gaps during modernization.

---

### Problem Solved
*   **Legacy Opacity:** Eliminates "black box" COBOL systems by automating the extraction of business logic and data relationships.
*   **Semantic Gap:** Bridges the disconnect between low-level procedural code (COBOL) and high-level business concepts (Domain Models).
*   **Validation Latency:** Provides an automated mechanism to validate new requirements against existing legacy constraints before development begins.

### Decision Rationale
*   **GitHub for Wikis:** Treats documentation as code (Docs-as-Code). Enables version control, audit trails, and collaboration on the generated taxonomies.
*   **Vector DB:** Enables semantic search rather than keyword search. Allows the AI to understand that "Cust_ID" in COBOL relates to "CustomerIdentifier" in the modern domain model.
*   **Semantic Model Specification:** Creates a standardized, machine-readable contract of the system's logic, facilitating automated comparison with the CDMS.
*   **Water UI / AI Platform:** Decouples the complex backend analysis from the user experience, providing a natural language interface for stakeholders to query the legacy system's logic.