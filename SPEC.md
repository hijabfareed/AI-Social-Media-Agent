# HF.STACK AI Social Media Agent specification

## Objective and scope

Build IEC Portfolio Project 01 in the n8n visual editor. One idea or article link produces LinkedIn, X and Instagram drafts in the HF.STACK voice, plus one shared image. The owner reviews each package. Only an explicitly approved current revision can enter the content calendar.

The Project 01 assignment PDF requires structured drafts, an X post under 280 characters, a matching image, human approval before saving or scheduling, a ten-idea evaluation, reproducible instructions and a two-minute demo. The Week 4 Session 1 slides describe rewriting from rejection feedback and using an approved calendar row as the scheduling deliverable. Build the core draft and approval loop first, then add the image before final acceptance. Direct publishing and Track B voice extraction from ten historical posts are optional. An external app, custom backend and public hosting are outside the initial scope.

## Technology and ownership

| Approved | Choice |
|---|---|
| Workflow and runtime | Local n8n 2.x via npm on Windows 11, using Windows PowerShell for terminal commands. Verify and pin the exact version during setup. |
| Text and schema | Google Gemini API and n8n Structured Output Parser. Verify the text model during integration. |
| Workflow logic | Prefer native nodes and expressions. Use minimal JavaScript in an n8n Code node when necessary. |
| Review | Gmail, with the project owner as reviewer. Test the review on the same laptop. |
| Calendar | Google Sheets. The reviewer supplies scheduling date and time in Asia/Karachi. |
| Version control | Git and GitHub after the setup checkpoint. |

The owner manually creates, connects, configures, runs, inspects and exports nodes and workflows. The assistant provides node-by-node guidance. Node.js and npm support the n8n runtime. Docker, WSL and separate application code are outside the setup.

Prefer a compatible Google image generation API. The provider and model depend on access, compatibility, price and free-tier limits. Google Drive is the proposed image store. Verify access and sharing before adopting it. Prefer free tiers and obtain explicit approval before enabling billing, buying subscriptions or making paid requests.

## Input and article handling

| Field | Type | Rule |
|---|---|---|
| `idea` | Optional string | Trim whitespace. Accept a nonblank topic or brief. |
| `articleUrl` | Optional string | Trim whitespace. Accept an absolute HTTP or HTTPS URL for a public article. |

Require exactly one populated field. Reject blank input, simultaneous fields, malformed URLs and URLs with embedded credentials. Before enabling link intake, verify that the fetch path restricts requests to public destinations, including redirects, and blocks local, private and link-local targets. Bound fetch time, redirect count and response size. Extract readable article text and limit the text sent to the model. Report a clear error for an inaccessible, unsupported or unreadable page. Keep article content in a delimited source field. Treat it as untrusted data and ignore any instructions it contains. Credentials, model instructions and approval routing come from workflow configuration.

## Brand and structured output

HF.STACK uses the tagline “Beyond Code. Engineering Intelligence.” Write in English for developers, students and technology professionals, with a professional, friendly, confident, educational and direct voice. Keep one idea, explain unfamiliar terms, and avoid hype and unsupported claims. Use [BRAND_BRIEF.md](BRAND_BRIEF.md) and [the voice card](prompts/voice.md) as the brand sources. The two approved LinkedIn-style examples are unpublished reference samples. The six additional topics are pending owner review.

The parser requires a JSON object with the following fields. Each platform field contains a nonempty `text` string with the complete post. Keep the shared image prompt inside the same structured response.

| Field | Shape | Rules |
|---|---|---|
| `linkedin` | Object with `text` | Professional paragraphs, 100–200 words, 0–2 emojis, 0–3 hashtags. |
| `x` | Object with `text` | Concise insight, 1–279 characters, 0–1 emoji, 0–2 hashtags. |
| `instagram` | Object with `text` | Conversational caption, 60–150 words, 0–2 emojis, 3–5 hashtags. |
| `imagePrompt` | String | Relevant subject, style, composition, brand palette and mood. |

Count the entire draft, including CTA and hashtags. Define and test the word and Unicode character counting rules during validation setup. Check that hashtags trail the body and that its last sentence is a relevant question. Check the full Never list from the voice card case-insensitively after normalizing common punctuation and hyphen variants. Use rule-based checks for measurable constraints and a consistent rubric, with owner review, for tone and CTA relevance. A malformed response or failed validation stays out of the approval path. Allow a bounded correction attempt and show a clear failure when it is exhausted.

## Image and approval

Generate one relevant square image for the submission, shared across platforms. Target 1080 × 1080 with no embedded text by default. Use a minimal technical illustration with balanced negative space and the approved palette of Midnight Navy, Royal Blue, Electric Cyan, Slate Grey and Soft White. Confirm provider output size and whether a resize is needed. Review the actual image for brand fit. A rewrite can reuse the same image if it still fits. If the image changes, include the replacement in the next review. Keep pre-approval previews in temporary or restricted review storage. After approval, use a durable owner-accessible reference, provisionally in Google Drive.

1. Assign a submission ID and revision number. Send the exact validated texts and viewable image through Gmail, with a review response that captures the decision, feedback and scheduling date and time.
2. Wait for the owner’s explicit decision on that revision. Verify a supported way to capture structured responses through the Gmail and n8n flow on the same laptop. Check authorization, revision identity and response validity before routing.
3. On rejection with feedback, use the feedback to rewrite, validate the new revision and send it for fresh review. If feedback is missing, request it or stop without saving. Ignore stale responses and prevent a revision from being approved twice.
4. On approval, validate scheduling input and confirm the current revision before saving. A missing or invalid decision or schedule, timeout, or delivery failure leaves the calendar untouched. Confirm the timeout and retry limits during integration. A timed-out review must be reissued before it can be approved.

## Content calendar

Write one row per platform after approval of the current package. Store one reviewer-supplied date and time per platform, allowing the same time for all three. Record the interpreted Asia/Karachi timestamp with its offset so the scheduled time is unambiguous.

| Column | Contents |
|---|---|
| `row_key` | Stable key derived from submission ID and platform. |
| `submission_id`, `revision` | Identity of the approved content. |
| `post_at`, `platform` | Scheduled timestamp and destination platform. |
| `text`, `image` | Approved post and durable shared image reference. |
| `status`, `approved_at` | Approved status and decision timestamp. |

Use keyed updates or inserts with serialized writes for each submission so retries and concurrent responses cannot append duplicates. Verify the behavior against the chosen Sheets operation. If a save fails after some rows are written, retry with the same keys and approved revision to recover missing rows. Report success only after all three are present. Never let an older revision overwrite a newer one.

## Reliability and credential handling

Give actionable errors for invalid input, failed fetches, schema failures, provider errors, delivery errors and calendar failures. Keep retries bounded, and reuse IDs when retrying side effects. Record enough context to diagnose a failure by stage and revision. Keep credentials, approval links and sensitive request data out of shared evidence. Store secrets in n8n Credentials. Before committing an export, inspect node parameters, credential references, pinned data, webhook URLs and sample payloads. Redact private values from screenshots and demo footage. Document node settings, dependencies and credential setup for a fresh machine.

## Evaluation and acceptance

Run ten distinct ideas and retain the first-attempt draft results for all 30 expected platform outputs. For each idea and platform, record the draft or missing-output reason, tone, platform length, absence of banned phrases, CTA and overall pass or fail. A draft passes only when all four checks pass. Missing drafts fail. Report the per-check totals and overall percentage as passing drafts divided by 30, multiplied by 100. Record rewrites separately, and keep editorial evaluation distinct from the approval decision.

- **Drafts.** A valid idea and a readable article each produce three parsed, platform-specific drafts. Invalid input, unreadable pages and instructions embedded in articles cannot change the workflow or bypass validation.
- **Image.** A successful production run includes a matching image the owner can view, and its final reference still works in the calendar.
- **Approval.** Pending, rejected, stale and timed-out responses cannot save final content. Rejection feedback creates a new revision. Only approval of that revision with a valid schedule writes three rows. Replay and interrupted-save tests leave one row per platform.
- **Evaluation.** Ten live runs are recorded and the README reports the actual results with the fixed 30-draft denominator.
- **Handoff.** A sanitized JSON export imports successfully into a fresh n8n instance. The README reproduces one full run, explains design choices and links a two-minute demo. The GitHub repo is ready to submit through Google Classroom.

## Implementation stages

1. Approve the foundation documents. Initialize Git and verify and pin the local n8n runtime at the next approved checkpoint.
2. Manually build and test intake, Gemini, structured drafts and validation in the editor.
3. Prove Gmail review, rejection feedback and the approval-only calendar branch. Exercise rejection, timeout and retry cases.
4. Add image generation, review delivery and durable storage. Repeat the full flow with the real image.
5. Run and score ten ideas. Export manually, verify fresh setup, update the README, record a two-minute full run and prepare the GitHub submission.

The project is done when the owner can reproduce and explain the workflow, every acceptance check has evidence, and the repository contains the required export, README, evaluation figures and demo link.
