This taxonomy provides a standardized pattern for writing clear, concise, and consistent Jira ticket summaries. It ensures summaries are actionable, descriptive, and aligned with Agile best practices.

Pattern

[Action Verb] [Object/Feature] [Purpose/Context]





Action Verb: Start with a clear, actionable verb (e.g., Implement, Fix, Update, Add, Remove, Investigate).



Object/Feature: Specify the component, feature, or entity being acted upon (e.g., User Login, Payment Gateway, Dashboard).



Purpose/Context: Provide a brief reason or goal for the action, including relevant context (e.g., to improve performance, to resolve bug, for compliance).

Guidelines





Length: Keep summaries under 100 characters to ensure clarity in Jira's UI.



Specificity: Be precise about the feature or issue; avoid vague terms like "thing" or "issue."



Context: Include enough detail to understand the "why" without overloading the summary.



Consistency: Use present tense for action verbs and avoid articles (e.g., "the," "a") where possible.



Avoid Jargon: Use terms understandable to all team members (technical and non-technical).

Examples





Implement User Login to support OAuth 2.0 authentication



Fix Payment Gateway to handle timeout errors



Update Dashboard to display real-time analytics



Add Email Notification for password reset requests



Remove Deprecated API to align with v2 migration



Investigate Database Lag in user query performance

Anti-Patterns to Avoid





Too Vague: "Fix bug in system" (lacks specificity)



Too Wordy: "Make changes to the user authentication system to improve security and performance" (exceeds character limit)



Passive Voice: "User profile is updated" (use active voice: "Update User Profile")



Missing Context: "Add Button" (lacks purpose: "Add Button to export reports")