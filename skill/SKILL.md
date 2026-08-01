---
name: crosspost
description: Create platform-native versions of one underlying idea for X, LinkedIn, Threads, and Bluesky without duplicating copy. Use when the user asks to crosspost, post everywhere, or adapt content for multiple social platforms.
---

# Crosspost

Adapt one idea for multiple platforms without turning it into the same fake post in four costumes.

## When to Activate

Use this skill when:

- The user wants to distribute one idea across multiple social platforms.
- A launch, update, release, essay, thread, memo, or changelog needs platform-specific versions.
- The user says "crosspost," "post this everywhere," or "adapt this for X and LinkedIn."

Do not activate for a single-platform rewrite unless the user also requests cross-platform planning.

## Core Rules

1. Never publish identical copy across platforms.
2. Preserve the author's claims, voice, and level of certainty.
3. Adapt to actual platform constraints, not audience stereotypes.
4. Keep each post focused on one main idea.
5. Do not invent facts, results, testimonials, urgency, CTAs, questions, or lessons.
6. Preserve important qualifiers, warnings, links, credits, and disclosures.
7. Do not publish, schedule, or call external services unless the user explicitly requests it and an authorized publishing workflow is available.

## Workflow

### Step 1: Identify the Source and Targets

Determine:

- The canonical source text.
- The requested platforms.
- The primary platform, if specified.
- Whether links, media, mentions, credits, or disclosures must be retained.
- Whether the user wants drafts only, sequencing advice, or publishing support.

If no primary platform is specified, choose the platform best matched to the source and state that assumption briefly.

If the source is missing or too incomplete to adapt faithfully, ask for it instead of inventing content.

### Step 2: Shape the Primary Version

Start with the strongest available source:

- An existing social post.
- An article or essay.
- A launch note.
- A thread.
- A memo or changelog.

Use `content-engine` first when the source still needs structural or voice shaping. Do not silently change the central claim while tightening it.

### Step 3: Capture the Voice Fingerprint

Use `brand-voice` first when the author's voice is not already available in the current session.

Reuse its `VOICE PROFILE`. Do not create a separate voice checklist unless the user explicitly requests a campaign-specific override.

When no voice profile or representative writing sample exists, stay close to the source rather than guessing at a persona.

### Step 4: Preserve Required Elements

Before adapting, mark any content that must survive every relevant version:

- Core claim and supporting evidence.
- Product, project, or release name.
- Required link.
- Author, collaborator, or source credit.
- Sponsorship, affiliate, or other disclosure.
- Safety, legal, or eligibility qualifier.
- Date or availability detail.

Shortening must not remove information that changes the meaning or makes the post misleading.

### Step 5: Adapt by Platform

#### X

- Compress aggressively while preserving the core claim.
- Lead with the sharpest claim, result, or artifact.
- Use a thread only when one post would materially distort or flatten the argument.
- If using a thread, make the first post understandable on its own.
- Avoid hashtags, generic filler, and unnecessary thread numbering.
- Leave room for required links or mentions when length is constrained.

#### LinkedIn

- Add only the context needed by readers outside the immediate niche.
- Use short paragraphs for scanability.
- Do not manufacture a founder story, career lesson, or professional takeaway.
- Do not add a closing question by default.
- Preserve a sharp or informal voice when that is how the author writes.

#### Threads

- Keep the copy direct, conversational, and readable.
- Do not manufacture slang, intimacy, or creator-style enthusiasm.
- Do not merely shorten the LinkedIn version.
- Prefer a compact standalone post unless the idea genuinely needs multiple entries.

#### Bluesky

- Keep the post concise and self-contained.
- Preserve the author's cadence and specificity.
- Avoid hashtags and feed-gaming language.
- Do not assume readers saw the version posted elsewhere.

### Step 6: Handle Edge Cases

- **Source already fits every platform:** Make small, meaningful changes to framing, rhythm, or context. Do not change words merely to satisfy the no-duplication rule.
- **Required text must be identical:** Legal disclosures, official names, quotations, links, and credits may remain verbatim. The surrounding post must still be adapted.
- **Quotation-heavy source:** Preserve quotation accuracy. Paraphrase surrounding commentary, not the quoted speaker.
- **Missing link or media:** Use a clear placeholder such as `[link]` or `[attach demo video]`. Do not fabricate a URL or describe unseen media as fact.
- **Multiple ideas in the source:** Select one main idea per post or propose a short series. Do not compress unrelated claims into one crowded post.
- **Character-limit uncertainty:** Produce a concise draft and flag that final length must be checked in the publishing interface. Do not claim an exact fit unless verified.
- **Sensitive or time-dependent claim:** Retain dates, qualifiers, and uncertainty. Flag anything that needs fact-checking.
- **User requests exact duplication:** Explain briefly that the skill produces native variants, then provide the closest faithful adaptations unless the user explicitly insists on identical copy.
- **User requests publishing:** Confirm the final copy, accounts, timing, links, and media before any publish action. Draft generation alone does not authorize posting.

## Posting Order

Default sequence:

1. Finalize the strongest native version.
2. Create variants for the remaining requested platforms.
3. Suggest timing or staggered publication only when the user asks for sequencing help.

Avoid cross-platform references such as "I posted this on X" unless that context is useful. Each version should normally stand on its own.

## Banned Patterns

Delete or rewrite these unless they appear intentionally in the source and match the author's voice:

- "Excited to share"
- "Here's what I learned"
- "What do you think?"
- "Link in bio" when no verified bio link exists
- Generic professional takeaway paragraphs
- Manufactured vulnerability or founder reflection
- Unsupported superlatives such as "game-changing"
- Fake urgency such as "You do not want to miss this"

## Output Format

Return:

1. The primary platform version.
2. One adapted version for each requested platform.
3. A concise note explaining the meaningful changes.
4. Any unresolved constraint, such as a missing link, media asset, disclosure, account mention, or publishing decision.

Label every draft with its platform. Keep notes separate from publishable copy so they cannot be pasted accidentally.

## Concrete Example

### Input

> Adapt this for X, LinkedIn, Threads, and Bluesky:
>
> We released local draft recovery today. If your browser closes while you are writing, your unfinished draft returns when you reopen the editor. It works automatically. Details: https://example.com/recovery

### Output

#### X

Your unfinished draft now survives a closed browser.

Local draft recovery is live and works automatically when you reopen the editor.

https://example.com/recovery

#### LinkedIn

We released local draft recovery today.

If your browser closes while you are writing, reopening the editor restores the unfinished draft automatically. There is nothing to configure.

Details: https://example.com/recovery

#### Threads

Closed the browser halfway through a draft?

The editor now restores that unfinished draft automatically when you come back.

https://example.com/recovery

#### Bluesky

Local draft recovery is live. Close the browser mid-draft, reopen the editor, and your unfinished work returns automatically.

https://example.com/recovery

#### Adaptation Note

X leads with the failure scenario, LinkedIn adds minimal product context, Threads uses a direct conversational setup, and Bluesky compresses the complete behavior into one concise statement.

## Quality Gate

Before delivering, verify that:

- Every version communicates the same central claim.
- Every version sounds like the same author.
- No platform version is padded, sanitized, or stereotyped.
- Publishable copy is not duplicated verbatim across platforms, except for required names, quotations, links, credits, or disclosures.
- Added context is necessary and supported by the source.
- No facts, results, CTAs, questions, or urgency were invented.
- Links, mentions, credits, qualifiers, and disclosures are preserved where required.
- Drafts are clearly separated from notes and unresolved placeholders.

## Related Skills

- `brand-voice` for reusable, source-derived voice capture.
- `content-engine` for source shaping and voice refinement.
- `x-api` for explicitly authorized X publishing workflows.