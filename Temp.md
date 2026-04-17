```
enrich the following skills.md to include how to install, key features, usage guideline

---
name: readme-generator
description: Analyzes the codebase to draft a comprehensive, professional GitHub README.md file. Use this when the user asks to "create a readme," "document this repo," or "draft documentation."
---

# README Generation Skill

## Purpose
This skill automates the creation of a high-quality README.md by scanning project structure, identifying technologies, and extracting setup instructions.

## Workflow
1. **Project Discovery**: Scan for manifest files (`package.json`, `requirements.txt`, `Cargo.toml`) and source directories.
2. **Analysis**: Determine project type (CLI, Web App, Library), primary languages, and dependencies.
3. **Structure**: Generate a draft using [GitHub Flavored Markdown (GFM)](https://github.com) with the following sections:
   - **Title & Badges**: Project name and status indicators.
   - **Description**: A clear "why" and "what".
   - **Features**: List key functionalities.
   - **Installation**: Precise, copy-paste-ready commands.
   - **Usage**: Short examples or code blocks.
   - **Testing**: How to run test suites.
   - **Contributing**: Brief guide for external developers.

## Guidelines
- **Be Concise**: Avoid long manifestos; keep it inviting and friendly.
- **Use Visuals**: Placeholder for screenshots or diagrams where applicable.
- **No Redundancy**: Do not include LICENSE or CHANGELOG content if those files already exist; link to them instead.

```