```
graph TB
    subgraph "Corpus Preparation (One-time / Incremental)"
        A[Sample Configurations,<br/>docs, schemas,<br/>best practices] -->|Ingest / Chunk / Embed| B[Vector Store / Knowledge Base]
        A -->|Convert to few-shot examples| C[Prompt Templates + Examples]
    end

    subgraph "Augmented Configuration Generation Workflow"

        D[User Requirements<br>natural language intent,<br>feature flags, env needs] -->|Input| E

        E[Prompt Engineering Layer<br>- RAG retrieval from corpus<br>- Few-shot examples<br>- Structured output instructions<br>- Chain-of-thought / self-critique] -->|Rich, contextual prompt| F

        F[LLM Core<br>with strong YAML/JSON reasoning] -->|Generated raw config| G

        G[Output Validation & Post-processing<br>- Schema validation<br>- Syntax check<br>- Semantic linting<br>- Safety guardrails] --> H

        H[Generated Configuration Artifact<br>→ application.yml<br>→ eip-framework.yaml<br>→ etc...]

        H -->|Accompanied by| J[EIP Framework<br>- Spring Boot starter] -->|Deployable| I
        
        I[REST API Service]
    end

    B -->|Retrieval Augmented Generation| E
    C -->|Few-shot / in-context learning| E

    %% Styling
    style F fill:#bbf,stroke:#333,stroke-width:2px,color:#000
    style E fill:#ff9,stroke:#333
    style H fill:#9f9,stroke:#333
    style J fill:#99f,stroke:#333

    classDef emphasis fill:#ffcccc,stroke:#c00,stroke-width:2px
    class F emphasis
```