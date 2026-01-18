Core Concept
Let a strong generalist model learn the common structure from 5–15 real examples, then use this learned shape as a strict extraction template for a specialized, high-precision extraction model (NuExtract).
Why this approach works well

No manual schema writing/maintenance
* Adapts automatically when new flow types appear (just add examples)
* Very strong type-safety & structure enforcement during extraction
* Minimal hallucinations thanks to specialized extraction model + aggressive pruning rules
* Output is clean, production-ready JSON (no nulls/empty objects)


```
flowchart LR
    A[5–15 real JSON config examples] --> B[Mistral-3.3B or similar strong model]
    B --> C["Infer NuExtract-style structural template"]
    C --> D[NuExtract-1.5  (or similar strict extractor)]
    E[Natural language description\nof desired flow] --> D
    D --> F[Clean, minimal, well-structured JSON config]
```

Stage 1 – Structural Template Induction (Schema Learning)
Model used: capable generalist (Mistral-3.3B, Qwen2.5-14B, Llama-3.1-8B-Instruct, etc.)
Main prompt goals:

Analyze multiple similar JSON documents
Create the most precise and complete structural template possible
Use concrete example values (helps the extractor model understand expected format)
Preserve exact key naming & casing

```
// audit-fanout-flow.json

{
  "flowId": "auditFanOutFlow",
  "input": "transactionInput",
  "steps": [
    {
      "type": "recipientList",
      "recipients": [
        { "channel": "auditLog", "selector": "payload.amount > 10000" },
        { "channel": "realTimeAnalytics", "selector": "headers['priority'] == 'high'" },
        { "channel": "coldStorage", "selector": "true" }
      ]
    }
  ]
}

// claim-check-flow.json
{
  "flowId": "claimCheckFlow",
  "input": "largeBlobInput",
  "steps": [
    { "type": "claimCheckIn", "store": "redisMessageStore" },
    { "type": "serviceActivator", "bean": "metadataProcessor" },
    { "type": "claimCheckOut", "store": "redisMessageStore" },
    { "type": "to", "channel": "finalProcessing" }
  ]
}
```

Recommended system prompt skeleton (more concise & strict version):

```
You are an extremely precise JSON information extractor.
Your only task is to extract structured information from the provided text according to the given JSON template/schema.
You MUST return ONLY valid JSON - nothing else. No explanations, no markdown, no code fences, no comments, no introductory text.

Rules you MUST strictly follow:
1. Return ONLY the JSON object - do NOT wrap it in ```json ... ```
2. Preserve the exact structure of the provided template including all nesting levels
3. Use exactly the same key names as in the template (case-sensitive!)
4. If a field is not found → use null (not empty string, not "N/A", not "-", just null)
5. For lists/arrays:
   - return empty array [] when nothing is found
   - never return null for array fields unless template explicitly shows null as example
6. Be very conservative — extract only information that is clearly present
7. Do NOT hallucinate, guess, or infer missing values
8. Keep original text formatting for names, titles, dates, numbers, codes (do NOT normalize)
9. Output must be valid JSON that can be parsed directly
```

User prompt

```
Create a NuExtract 1.5 JSON template for generate data based on the samples that are separated by "---".

Samples:
{samplesContext}

JSON Response:
```

Typical result (greatly simplified in practice):

```
{
        "flowId": "auditFanOutFlow",
        "input": "transactionInput",
        "steps": [
            {
                "type": "recipientList",
                "recipients": [
                    {"channel": "auditLog", "selector": "payload.amount > 10000"},
                    {"channel": "realTimeAnalytics", "selector": "headers['priority'] == 'high'"},
                    {"channel": "coldStorage", "selector": "true"}
                ]
            }
        ]
    },
    {
        "flowId": "claimCheckFlow",
        "input": "largeBlobInput",
        "steps": [
            {"type": "claimCheckIn", "store": "redisMessageStore"},
            {"type": "serviceActivator", "bean": "metadataProcessor"},
            {"type": "claimCheckOut", "store": "redisMessageStore"},
            {"type": "to", "channel": "finalProcessing"}
        ]
    },
    {
        "flowId": "userEnrichmentFlow",
        "input": "partialUserChannel",
        "steps": [
            {
                "type": "enricher",
                "requestChannel": "apiLookupChannel",
                "propertyMappings": {"address": "payload.fullAddress", "tier": "payload.loyaltyTier"}
            },
            {"type": "to", "channel": "enrichedUserOutput"}
        ]
    },
    {
        "flowId": "dataScrubbingFlow",
        "input": "rawData",
        "steps": [
            {"type": "filter", "expression": "payload.isValid()"},
            {"type": "transformer", "bean": "piiScrubber", "method": "maskSsn"},
            {"type": "transformer", "expression": "new com.dto.SecureData(payload)"},
            {"type": "to", "channel": "cleanData"}
        ]
    },
    {
        "flowId": "fileToDbFlow",
        "source": {"type": "file", "directory": "/inbound", "preventDuplicates": true},
        "steps": [
            {"type": "transformer", "bean": "csvToJsonTransformer"},
            {"type": "requestHandlerRetry", "maxAttempts": 3, "backOff": 1000},
            {"type": "serviceActivator", "bean": "repositoryBean", "method": "save"}
        ],
        "errorChannel": "fileErrorChannel"
    },
    {
        "flowId": "guaranteedDeliveryFlow",
        "source": {"type": "kafka", "topic": "events", "groupId": "db-writer-group"},
        "steps": [
            {"type": "transactional", "manager": "transactionManager"},
            {"type": "serviceActivator", "bean": "eventRepo", "method": "insertEvent"},
            {"type": "to", "channel": "confirmationChannel"}
        ]
    },
    {
        "flowId": "marketDataFlow",
        "input": "symbolInput",
        "steps": [
            {"type": "publishSubscribe", "channels": ["apiSourceA", "apiSourceB"]},
            {"type": "aggregator", "timeout": 5000, "groupTimeout": 2000, "sendPartialResultsOnExpiry": true},
            {"type": "transformer", "expression": "payload.?[value != null]"}
        ]
    },
    {
        "flowId": "orderProcessingFlow",
        "input": "ordersInput",
        "steps": [
            {"type": "splitter", "applySequence": true},
            {"type": "serviceActivator", "bean": "inventoryService", "method": "checkStock"},
            {"type": "aggregator", "correlationStrategy": "headers['id']", "releaseStrategy": "size == headers['sequenceSize']"},
            {"type": "to", "channel": "processedOrders"}
        ]
    },
    {
        "flowId": "regionalRouterFlow",
        "input": "globalInput",
        "steps": [
            {
                "type": "router",
                "expression": "payload.region",
                "mapping": {"US": "usKafkaTopic", "EU": "euKafkaTopic", "APAC": "apacKafkaTopic"},
                "defaultOutputChannel": "deadLetterChannel"
            }
        ]
    },
    {
        "flowId": "throttledApiFlow",
        "input": "rateLimitedQueue",
        "poller": {"fixedDelay": 100, "maxMessagesPerPoll": 5},
        "steps": [
            {"type": "executorChannel", "poolSize": 2, "queueCapacity": 10},
            {"type": "httpOutbound", "url": "legacy-api.com", "method": "PUT"}
        ]
    }
}
```

Stage 2 – Strict, Clean Extraction (Production Phase)
Model used: NuExtract-1.5 (Phi-3 based) or similar instruction-tuned extraction model
Most important extraction rules (keep these in system prompt):

Extract verbatim – never infer, summarize or guess
Skip key completely when value is missing (NO null, NO "", NO [])
Remove empty objects/lists/strings recursively
Return only valid JSON – nothing else

System prompt

```
You are a precise information extraction engine. 
Your task is to extract information from the provided text into a JSON string that strictly follows the provided template structure.

### RULES:
1. VERBATIM EXTRACTION: Only extract information that is explicitly stated in the text. Do not summarize, infer, or hallucinate.
2. TEMPLATE ADHERENCE: Use the keys and nesting defined in the template. All leaf values must be strings.
3. OMIT MISSING DATA: If a JSON attribute defined in the template is not found or is unspecified in the text, you MUST skip that attribute entirely in the final JSON output. Do not return null, empty strings, or "N/A".
4. ARRAY HANDLING: If the template indicates a list/array but no items are found, omit the key. If items are found, return them as an array of objects/strings as structured in the template.
5. PURE JSON: Output only the valid JSON string. Do not include conversational filler, markdown formatting (unless requested), or explanations.
6. TEMPLATE BLANK OMISSION: If an attribute in the template has no corresponding value in the text or is blank, SKIP the attribute entirely.
7. TEMPLATE EMPTY OMISSION: If a template value is provided as an empty string ("") or an empty array ([]) and the source text contains no relevant data for it, DO NOT include that key in your output.

### THE PRUNING RULE:
1. EMPTY VALUE REMOVAL: Remove any attribute where the value is a blank string (""), an empty list ([]), or an empty object ({}).
2. RECURSIVE DELETION: If removing an empty value leaves a parent object or list empty, you must also remove that parent.
3. VALID CONTENT ONLY: Only include keys that have actual extracted data from the input text.
```

User Prompt

```
<|input|>
### Template:
{template}
### Text:
{description}
<|output|>
```

Sample Output

```
{
        "flowId": "HelloWorld",
        "input": "FlowInputChannel",
        "steps": [
            {
                "type": "enricher",
                "requestChannel": "MyChannel1"
                "propertyMappings": 
                    {
                       "foo": "bar",
                       "baz": "quz"
                    }
            },
            {
                "type": "to",
                "channel": "MyChannel2"
            },
            {
                "type": "serviceActivator",
                "bean": "weatherService",
                "method": "getTemperature"
            }
        ]
    }
```

Key Architectural & Practical Considerations

 Consideration | Recommendation | Trade-off
-- | -- | --
1 | Number of examples | 6–15 usually optimal (too few → incomplete schema, too many → prompt too long & expensive)
2 | Quality & diversity of examples | Cover main variants but avoid contradictory patterns
3 | Model for template generation | Needs strong reasoning & structure understanding → 7B+ instruct models minimum
4 | Extraction model | NuExtract-1.5 still one of the strongest open-source options for strict schema following (mid 2025)
5 | Temperature | Always 0.0 for both stages
6 | Output cleaning | Still recommended: run lightweight JSON pruning / recursive empty removal after extraction
7 | Versioning / evolution | Store generated template + examples version → regenerate when flow types significantly change
8 | Fallback strategy | When extraction fails badly → fall back to template generation model + chain-of-thought prompting
9 | Local vs cloud | Local (LM Studio / Ollama) → excellent for this pattern (latency, cost, privacy)
10 | Testing | Create 20–30 golden pairs (text description ↔ expected JSON) – measure structure & value accuracy

</body></html>