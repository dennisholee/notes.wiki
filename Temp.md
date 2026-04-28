```

AI Workflow | How it works | Problem it Solves | Comparison to Inner/Outer Loop
-- | -- | -- | --
Test-Driven Copilot (TDD) | You write a test first; Copilot writes the implementation to pass it. | Accuracy & Intent: Forces Copilot to follow your logic rather than just "guessing" code. | More Disciplined: The Inner Loop becomes slower but higher quality, making the Outer Loop validation much faster.
Chat-Centric (Conversational) | You describe the whole feature in Copilot Chat and copy-paste the result. | Onboarding/Speed: Great for unfamiliar languages or boilerplate-heavy tasks. | Higher Risk: Bypasses the iterative "micro-loops" of typing; relies heavily on the Outer Loop to catch "hallucinations" in large blocks of code.
Agentic / "Hands-Off" | You give an AI agent (like GitHub Copilot Workspace) a task; it writes and tests it. | Developer Toil: Solves the "blank page" problem by doing the bulk work for you. | Supervisory: The developer moves almost entirely to the Outer Loop (Reviewer role), losing the "flow state" of the Inner Loop.
Snippet-Only (Passive) | Copilot is treated as a "smarter autocomplete" only, ignoring Chat or PR features. | Distraction: Prevents AI from "taking over" the architecture or style of a project. | Slower: Doesn't leverage the Outer Loop for AI-assisted reviews, missing out on 50% of the efficiency gains.


```