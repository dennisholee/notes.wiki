Notes

Format: [Namespace].[Domain].[Entity].[Action][Version] (e.g., com.company.sales.OrderPlacedV1).

Event: com.company.sales.OrderPlacedV1
Description: Customer placed an order.
Payload: {orderId: string, customerId: string, totalAmount: number, timestamp: ISO8601}
Version Notes: V1 includes basic order details.



Guideline | Purpose | Rule | Example | Tip
-- | -- | -- | -- | --
Use Consistent Namespace | Prevent naming collisions | Start with reverse-domain or system prefix (e.g., com.company) | com.company.sales.OrderPlacedV1 | Use app.[system] for internal systems
Align with Business Domains | Reflect business context | Use domain from DDD or business glossary | com.company.banking.TransactionCompletedV1 | Validate with domain experts
Specify Entity Clearly | Identify event subject | Use singular, specific noun | com.company.sales.OrderPlacedV1 | Avoid generic terms like Event
Use Past-Tense Action Verbs | Indicate completed action | Use past-tense verbs | com.company.sales.OrderPlacedV1 | Align with domain terms
Include Versioning | Support schema evolution | Append V[number]; increment for changes | com.company.sales.OrderPlacedV2 | Use V1 for first version
Ensure Uniqueness | Avoid ambiguity | Combine namespace, domain, entity, action, version | com.company.inventory.ProductDepletedV1 | Test for external system integration
Document Event Schema | Clarify purpose and payload | Document name, description, payload, version notes | com.company.sales.OrderPlacedV1 (see schema) | Use schema registry
Validate with Stakeholders | Ensure clarity | Review names with developers and business | com.company.payments.TransactionFailedV1 | Include in PR reviews
Use Tools for Standards | Automate compliance | Implement linters or CI/CD checks | Regex: [Namespace].[Domain].[Entity].[Action]V[Number] | Integrate with event brokers
Handle Deprecation | Manage schema transitions | Publish old and new versions; document timelines | com.company.sales.OrderPlacedV1 and V2 | Notify consumers 3–6 months ahead
