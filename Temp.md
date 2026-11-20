For a global bank’s Customer Data Mastering (MDM) service, entitlements shift away from SaaS pricing tiers and toward regulatory compliance, cross-border data residency, data sensitivity, and operational risk.
To adapt the 4-block infographic structure for a global banking MDM platform, use these tailored domain elements and visual labels:

1. The Core Inputs (The "4 Pillars" of Banking MDM)

Instead of "Who bought what," the inputs focus on Legal Entity, Jurisdiction, and Data Sensitivity:
• 🏛️ Who is Asking (Identity & Legal Entity):
	• Principal: Relationship Manager (RM), KYC/AML Analyst, Downstream Core Banking App, or Regulatory Reporting Bot.
	• Bank Line of Business (LoB): Wealth Management, Retail, Corporate & Investment Banking (CIB).
	• Booking Center / Legal Entity: e.g., HSBC Hong Kong, Citi UK, JPMorgan US.
• 📁 What Data is Requested (Customer Record & Classification):
	• Entity Type: Retail Individual, High-Net-Worth Individual (HNWI), Corporate Parent/Subsidiary.
	• Data Domain / Attributes: Public Profile, PII (Passport/SSN), Tax Residency (CRS/FATCA), Beneficial Ownership (UBO), or Adverse Media/PEP status.
	• Sensitivity Tier: Public, Internal, Confidential, or Restricted / VIP (e.g., Politically Exposed Persons, Private Bank clients).
• ⚡ What Action is Requested (MDM Operation):
	• Read / Search: Golden Record lookup, Fuzzy Match search.
	• Write / Mutate: Create prospect, Update address, Merge/Unmerge duplicates, Override survivorship rules.
	• Propagate: Downstream event subscription / bulk export.
• 🌐 Where & Why (Jurisdiction & Purpose):
	• Cross-Border / Residency: Request origin vs. Data hosting jurisdiction (e.g., EU GDPR, Swiss Banking Secrecy, China PIPL, HK PDPO).
	• Purpose of Use: Onboarding, AML Screening, Marketing, Regulatory Audit.

2. The Real-Time Constraints (Risk & Governance "Gauges")

In banking MDM, dynamic state is driven by data quality, consent, and compliance gates rather than billing quotas:
• 🛡️ Customer Consent & Privacy Flags: Active marketing opt-in, GDPR "Right to be Forgotten" lock, or cross-border sharing consent.
• 🚦 Record Lifecycle & KYC Status: Prospect, Active, Dormant, Offboarded, or Under Investigation / Legal Hold (blocks edits/merges).
• 📊 Rate & Bulk Thresholds: API throttling to prevent mass PII scraping (e.g., "Max 500 Golden Record lookups/hour").

3. The Decision Engine (The "Policy & Compliance Gate")

Place a central shield or logic hub where banking policies evaluate the inputs:
• Data Residency & Secrecy Rules: Blocks cross-border PII transfer if the requesting booking center lacks legal clearance.
• Maker-Checker (4-Eyes) Rules: High-risk actions (e.g., merging two Golden Records or editing VIP PII) trigger a pending approval state rather than an instant write.
• Dynamic Data Masking (DDM): Evaluates which fields to redact on the fly.

4. The Output (Granular Enforcement, Not Just Binary)

Unlike SaaS (Allow vs. Upsell), banking MDM requires field-level redaction and auditability:
• ✅ Full Access: Return unmasked Golden Record + log to immutable audit trail.
• 🎭 Masked / Partial Access: Allow record view, but mask PII (e.g., return ***-**-1234 for SSN or hide Private Bank wealth tier).
• ⏳ Hold for Approval: Route mutation (e.g., Golden Record Merge) to a Data Steward queue.
• ❌ Deny + Compliance Alert: Block cross-border access + trigger SIEM/Data Loss Prevention (DLP) alert for suspicious PII queries.

Infographic Flow Summary (Visual Tagline)

Inputs (LoB + Data Sensitivity + Action + Jurisdiction) → Compliance & Policy Engine (Residency + Consent + KYC State) → Enforced Outcome (Unmasked / Masked / 4-Eyes Hold / Blocked + Audit Log)
If you'd like to refine this for your presentation or architecture deck, let me know:
• Your target audience (e.g., Risk/Compliance officers, Enterprise Architects, or Engineering teams)
• Any specific regulatory regimes you want highlighted (e.g., GDPR, MAS, HKMA, Fed/OCC)
I can generate Mermaid.js diagram code for instant rendering or write the exact visual copy blocks for a slide deck.
