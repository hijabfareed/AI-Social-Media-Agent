# HF.STACK AI Social Media Agent

IEC Agentic AI Developer Course · Portfolio Project 01

HF.STACK is a professional technology brand focused on full-stack development, agentic AI and intelligent automation. Its tagline is “Beyond Code. Engineering Intelligence.” This project plans to turn one idea or article link into three brand-specific posts and one matching image, then send the package to the owner for review.

## Status

Phase 2.5 establishes the specification and documentation. Runtime setup, workflow implementation, credential configuration, live evaluation, workflow export and demo are pending.

## Planned workflow

1. Submit an idea or a public article link in n8n. Gemini drafts LinkedIn, X and Instagram posts and an image prompt, using HF.STACK’s written voice card.
2. Parse and validate the drafts. Generate one matching square image for the package.
3. Send the package to the owner through Gmail. The owner approves with a schedule or rejects with feedback. A rewritten package goes back for fresh approval.
4. Save the approved posts and shared image reference to a Google Sheets calendar using Asia/Karachi scheduling times. Direct publishing and Track B historical voice extraction are optional.

## Technology

| Component | Plan |
|---|---|
| Editor and runtime | Local n8n 2.x through npm on Windows 11. Exact version pending setup verification. |
| Text | Google Gemini API with n8n Structured Output Parser. Exact Gemini model pending integration. |
| Validation | Native n8n nodes and expressions where possible, with minimal JavaScript in Code nodes when needed. |
| Image | Prefer a compatible Google image generation API. Provider and model pending access and pricing checks. Google Drive is proposed for durable storage. |
| Review and calendar | Gmail for the owner’s review on the same laptop initially, and Google Sheets for approved rows. |
| Version control | Git and GitHub after approval of the setup stage. |

## Project files

| Path | Purpose |
|---|---|
| [SPEC.md](SPEC.md) | Requirements, workflow design, evaluation protocol and completion checks. |
| [AGENTS.md](AGENTS.md) | Instructions for assistants supporting the manual build. |
| [.gitignore](.gitignore) | Patterns for local files Git should leave out. |
| [BRAND_BRIEF.md](BRAND_BRIEF.md) | HF.STACK brand identity and editorial rules. |
| [prompts/voice.md](prompts/voice.md) | Voice card and two approved unpublished samples. |
| [REFERENCE_LIBRARY_README.md](REFERENCE_LIBRARY_README.md) and [prompts/examples/](prompts/examples/) | Guide to the six draft reference topics and their image prompts. |

## Planned setup and usage

The owner follows SpecFirst and builds each stage in the n8n editor. Confirm requirements and acceptance criteria before a stage, then run and inspect each node before connecting the next one.

After setup approval, verify and pin the n8n 2.x version and document the Windows PowerShell launch commands. During integration, document how to add Gemini, Gmail and Google Sheets credentials in n8n, which image credentials are needed, and how to prepare the calendar columns. Add import instructions once the owner exports the completed workflow. Prefer free tiers and confirm service costs before using paid operations.

For a full run, submit one valid input, inspect the drafts and image, and open the owner’s Gmail review on the same laptop. For approval, enter the intended scheduling times in Asia/Karachi. Check that three approved rows appear in Google Sheets, one per platform. Also test rejection with feedback and confirm the rewritten revision waits for fresh approval.

## Evaluation and deliverables

Run ten different ideas and score all 30 expected drafts for brand tone, platform length, absence of banned phrases and a relevant question CTA. Count missing drafts as failures. The overall rate is the number passing all four checks divided by 30, multiplied by 100. Actual results will be added after live evaluation.

- **Workflow JSON** — pending manual export and fresh-import verification.
- **Reproducible README and evaluation figures** — foundation drafted, to be updated after setup and live testing.
- **Two-minute demo link** — pending recording of a complete run.
- **GitHub repository** — pending setup and submission through Google Classroom.

## Credential security

Configure secrets in n8n Credentials. Review workflow JSON, pinned data, screenshots and staged files before sharing. The ignore rules leave sanitized workflow exports, prompts, documentation, evaluation results and approved evidence eligible for tracking. Git ignore rules do not remove secrets already tracked or committed, and they cannot detect secrets inside workflow JSON.
