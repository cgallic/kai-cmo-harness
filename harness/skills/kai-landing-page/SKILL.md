---
name: kai-landing-page
description: Produce complete landing page copy using perception engineering and conversion frameworks. Generates hero section, value props, social proof blocks, objection handlers, and CTA — all scored against quality gates. Use when "landing page", "sales page", "LP copy", "write a landing page", "hero section", "conversion page", "signup page", or any request to produce persuasive page copy that converts visitors.
---

Produce a complete landing page using perception engineering + CRO principles. Every section scored.

## Phase 0: Load Product Context

Check if `MARKETING.md` exists in the **project root** (same directory as CLAUDE.md, README.md, package.json).

**If it exists:** Read it — skip product discovery questions. It has the product name, ICP, value prop, monetization, brand voice, current channels, and competitive landscape.

**If it does NOT exist:** Auto-explore the codebase to create it in the **project root** (next to CLAUDE.md). Do NOT ask the user what the product is. Read CLAUDE.md, README.md, PROJECT.md, package.json, landing pages, and any project files. Search for email/ad/analytics config. Then create `MARKETING.md` using the template from `/kai-email-system`. Present draft to user for confirmation.

---

## Phase 1: Page Discovery

Read from `MARKETING.md`. Only ask about things not covered there:

1. **Traffic source** — cold (ads), warm (content), hot (referral)? Determines awareness level.
2. **Goal** — signup, demo request, purchase, waitlist, **phone call**?
3. **Existing page** — rewrite or net-new?
4. **Proof available** — testimonials, case studies, metrics, logos?
5. **Phone-based capture** — does this business receive phone calls? If yes, the primary CTA should be **"Call Now"** routed to a tracked, answered number (staff, an answering service, or an AI receptionist), under the Phone Capture Fit Rule. For service businesses (legal, medical, home services, contractors), phone calls convert 5-10x higher than form fills.

## Phase 2: Page Architecture

Load these before planning:
- `knowledge/frameworks/content-copywriting/perception-engineering.md`
- `knowledge/checklists/landing-page-messaging-checklist.md`
- `knowledge/playbooks/landing-page-messaging-workflow.md`
- `knowledge/playbooks/conversion-rate-optimization.md`

Generate a page wireframe (sections in order) before writing copy:

### Standard SaaS Landing Page Structure

| Section | Purpose | Perception Layer |
|---------|---------|-----------------|
| **Hero** | Hook + promise + CTA | Perception — destabilize cached beliefs |
| **Problem** | Agitate the pain | Perception — re-index virtues as vices |
| **Solution** | Your approach (not features) | Context — shift what feels allowed |
| **How It Works** | 3-step simplification | Context — genre-shift (complex → simple) |
| **Social Proof** | Testimonials, logos, metrics | Permission — remove risk |
| **Features/Benefits** | What they get (outcome-framed) | Context — expand possibility |
| **Objection Handler** | Address top 3 objections | Permission — remove consequences |
| **Pricing/CTA** | Final push + urgency | Permission — future pacing |
| **FAQ** | Catch remaining doubts | Permission — double binds |

Adapt to the product. Not every page needs every section.

### Approval Gate

Present the wireframe before writing copy.

### Preflight Variant Lab

Before writing the full page, create a dry-run variant lab:

- **5 hero angles**: headline, subhead, CTA, traffic source, awareness level
- **3 offer frames**: direct outcome, risk removal, or urgency
- **3 proof plans**: testimonials, metrics, demos, screenshots, or founder story
- **Kill list**: rejected angles with the reason

Score each variant:

| Factor | Score | Question |
|--------|-------|----------|
| Audience fit | 1-5 | Does it match the persona and traffic source? |
| Clarity | 1-5 | Is the offer understandable above the fold? |
| Proof readiness | 1-5 | Can the page support the claim with real evidence? |
| Differentiation | 1-5 | Does it avoid generic category copy? |
| Conversion fit | 1-5 | Does the CTA match user intent? |

Only carry variants scoring **20/25+** into copy production. Save the lab to `workspace/landing-pages/_variant-lab.md`. Ask for approval before turning a variant into final copy.

## Phase 3: Copy Production

Write each section following perception engineering layers:

### Hero Rules
- Headline: 6-12 words. State the outcome, not the product.
- Subhead: 15-25 words. Qualify the audience and expand the promise.
- CTA: a verb and the immediate target (“View plans” for a pricing link)
- **Phone CTA (service businesses):** "Call Now — Free Consultation" with a tracked, answered number. Display phone number large and clickable. Whoever answers (staff, an answering service, or an AI receptionist) should cover 24/7, qualify the caller, and book appointments.
- Above the fold: headline, subhead, CTA, one visual and any terms needed to decide.

### Copy Rules (all sections)
- No banned words (leverage, utilize, synergy, etc.)
- No AI slop ("In today's rapidly evolving...")
- Sentences under 20 words
- Bold the benefit, not the feature name
- Every claim needs proof (stat, testimonial, or specific example)
- One CTA per section (same destination, varied wording)

### Perception Engineering Application
- **Perception layer**: First 2 sections. Destabilize what they think they know.
- **Context layer**: Middle sections. Shift the frame so your solution feels inevitable.
- **Permission layer**: Final sections. Remove every reason NOT to act.

## What does the click do?

For interface copy, trace the control to its destination, handler and resulting state. A screenshot establishes wording alone. Flag unknown behavior in the review and withhold unsupported claims.

Put the benefit in the surrounding copy. Name the immediate action and target on the control. Hide the body and read the title, values and buttons. Restore only details that change a decision, beside the choice and before commitment. Preserve required disclosures, accessible names, localization variables and plural forms.

Adapted from [Better Microcopy](https://github.com/rileycx/better-microcopy) (0BSD).

- Check affected accounts or counts, permissions, charges today and at renewal, deadlines, cancellation effects and recovery where relevant. Cut instructions that repeat visible controls.
- Distinguish empty, pending, failed and completed states. On failure, say what failed, what was saved if known and which recovery action exists. A queued message cannot be labeled delivered.
- Follow the path from traffic promise to landing page, form and confirmation. Give one label per action in screen order, with necessary terms beside it. Check long values, small screens and zero, one and many items. Leave accurate labels alone.

**Example.** If a plan card opens a comparison, use “Compare plans”. If a later button submits a registration for review, use “Submit registration”. Show “Registration submitted” only after acceptance for review. Reserve “Active” for confirmed activation.

## Phase 4: Quality Gates

Score the full page:

1. **Four U's >= 12/16** (page-level score)
2. **Zero banned words**
3. **Zero AI slop**
4. **Landing page messaging checklist** — run against `landing-page-messaging-checklist.md`
5. **Perception engineering checklist** — run against `knowledge/checklists/perception-engineering-checklist.md`
6. **Single consistent CTA** throughout
7. **Proof in every section** (no unsupported claims)

## Phase 5: Output

```markdown
# Landing Page Copy: [Product Name]

> **Kai root note:** `knowledge/`, `harness/`, and `scripts/` paths in this skill live in the Kai install, not the user's project. Resolve them against the first ancestor directory of this SKILL.md that contains a `knowledge/` folder (the Kai plugin root, `~/.claude/kai`, or the kai-cmo-harness repo). `MARKETING.md`, `memory/`, and any output files live in the current project. If a referenced `scripts/` command is not available in this install, say so, skip it, and continue with the file-based guidance — never fabricate its output.

## Meta
- **Target audience:** [persona]
- **Traffic source:** [cold/warm/hot]
- **Goal:** [conversion action]
- **Word count:** [X]

## Hero
[headline, subhead, CTA, supporting text]

## Problem
[copy]

## Solution
[copy]

## How It Works
[3 steps]

## Social Proof
[testimonials, metrics, logos]

## Features/Benefits
[outcome-framed feature blocks]

## Objection Handler
[top 3 objections addressed]

## Final CTA
[closing copy + CTA]

## FAQ
[5-7 questions]

## Quality Gate Results
[scores]
```

Save to `workspace/landing-pages/[product-slug].md`.
