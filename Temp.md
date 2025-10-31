Below is a **1–5 scorecard** for evaluating **orchestration configuration capability**—defined as the ability to configure, chain, and aggregate results from **multiple API calls** in a workflow/orchestration system (e.g., n8n, Apache Airflow, Temporal, Step Functions, custom code, etc.).

| **Score** | **Criteria Description** | **Key Indicators** |
|-----------|---------------------------|--------------------|
| **1** | **No orchestration support** | - Only single API calls possible<br>- No way to chain or combine results<br>- Hard-coded endpoints only |
| **2** | **Basic sequential chaining** | - Can call APIs one after another (linear only)<br>- Results passed manually via code/variables<br>- No error handling or aggregation logic |
| **3** | **Configurable sequential + simple aggregation** | - Visual/configurable workflow (e.g., JSON/YAML)<br>- Supports loops, conditionals, basic merging (e.g., concat arrays)<br>- Manual error retry or skip |
| **4** | **Advanced orchestration with dynamic aggregation** | - Parallel + conditional branching<br>- Built-in aggregation functions (merge, reduce, transform)<br>- Error handling, retries, fallbacks<br>- Dynamic routing based on prior results |
| **5** | **Enterprise-grade, declarative, and extensible orchestration** | - Full DAG support with dependencies<br>- Schema-based result mapping & transformation (e.g., JSONPath, JQ)<br>- Auto-scaling, monitoring, versioning<br>- Plugin system for custom aggregators<br>- Audit logs, rollback, and testing sandbox |

---

### **How to Use the Scorecard**
1. Evaluate your tool/platform against each indicator.
2. Assign the **highest score** where **all** criteria are fully met.
3. Use intermediate values (e.g., 3.5) if partially met.

---

### **Example Evaluations**
| Tool | Score | Rationale |
|------|-------|---------|
| Raw `requests` in Python script | **1** | Single calls only |
| Postman Collection Runner | **2** | Sequential, manual variable pass |
| n8n (with Merge node) | **4** | Parallel, merge, error handling |
| AWS Step Functions + Lambda | **5** | Full DAG, state machine, built-in retry/aggregation |
| Custom Node.js with Promises | **2.5** | Sequential + basic `.then()`, no UI/config |

Let me know the tool you're evaluating — I can score it for you.