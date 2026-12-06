# Project instructions for assistants

- The owner builds the workflow manually in the n8n visual editor. Guide one node at a time. Explain its purpose, configuration fields, expressions, inputs, outputs and how the owner can test it. The owner performs editor actions, configures credentials, executes nodes and exports workflows. Do not generate a complete ready-to-import workflow.
- Follow SpecFirst. Read the current spec and brand sources, propose a small stage with acceptance criteria, get the owner’s approval for that stage and review evidence before moving on. Obtain approval before installations, system changes, architectural changes, billing or paid API requests.
- Use Windows PowerShell for terminal instructions. Say where to run each command and what result to expect. Explain code line by line in beginner-friendly language. Keep filesystem edits within the approved stage.
- Prefer native n8n nodes and expressions. Use small JavaScript Code nodes only where needed. Keep this project in n8n.
- Protect `BRAND_BRIEF.md`, `REFERENCE_LIBRARY_README.md`, `prompts/voice.md` and reference examples. Ask the owner before changing them. Describe the approved writing samples as unpublished and use additional examples only after owner review.
- Keep secrets in n8n Credentials. Use placeholders in docs. Check exports, pinned data, evidence and Git changes for credentials and private approval links before sharing.
- Test normal and failure paths at each stage. Exercise invalid input, failed validation, rejection with rewrite, stale or expired review, valid approval and duplicate prevention before claiming the release works.
- Record what the owner actually ran and observed. Label pending work clearly. Never fabricate execution output, evaluation scores, screenshots or demo links.
- Once Git is authorized, make small, meaningful commits after approved stages. Review the staged changes before each commit and keep unrelated files out.
