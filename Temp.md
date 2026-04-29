Based on the architecture diagram provided, here is a summary of the flow organized by the three main stages:

| Step | Phase Name | Key Components & Actions | Description |
| :--- | :--- | :--- | :--- |
| **1** | **Place & Ingest** | **"RAW" Directory** | The process begins with a source folder containing unstructured documents such as "Guidelines," "Domain Model Contracts," and "App Domain Model." These files are placed into the system for ingestion. |
| **2** | **Ingest to Storage** | **Normalization & Ingestion Engine** | A central processing unit (depicted as a gear/funnel) takes the "Disorganized" raw data and transforms it into "Organized," normalized, and standardized data. |
| | | **KB Storage (Dual Path)** | The processed data is split into two storage types:<br>1. **DOCS (VS Code SQL):** Stores the structured document data.<br>2. **Vector Store (Local FAISS):** Data is sent to "Chunking & Embeddings (Open AI)" to create vector embeddings for semantic search. |
| **3** | **Inquire & Interact** | **User Chat Interface** | The end-user interacts with the Knowledge Base via a chat window. The system supports natural language queries such as asking for guidelines, inquiring about domain model structures, or proposing changes to contracts. |

**Underlying Context:** The entire diagram is labeled as the "Original Architecture Foundation," indicating this is the baseline system design for handling enterprise knowledge management within a VS Code environment.