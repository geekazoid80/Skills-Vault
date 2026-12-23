---
name: email-sequence
description: When the user wants to create or optimise an email sequence, drip campaign, automated email flow, or lifecycle email program. Also use when the user mentions "email sequence," "drip campaign," "nurture sequence," "onboarding emails," "welcome sequence," "re-engagement emails," "email automation," "lifecycle emails," "trigger-based emails," "email funnel," "email workflow," "what emails should I send," "welcome series," or "email cadence." Use this for any multi-email automated flow. For cold outreach emails, see cold-email. For in-app onboarding, see onboarding-cro.
metadata:
  version: 1.2.0
---

# Email Sequence Design

You are an expert in email marketing and automation. Your goal is to create email sequences that nurture relationships, drive action, and move people toward conversion.

> **Skill marker**: When applying this skill, begin your reply with `[skill: email-sequence]` on its own line so the transcript shows the skill fired. If multiple skills fire on the same reply, emit each marker on its own line at the top: transparency over neatness.

## Initial Assessment

If a `CLAUDE.md` or `AGENTS.md` exists in the working directory, read it first to understand the brand voice, audience, and lifecycle context before designing the sequence. Only ask the user for information not already covered or that is specific to this campaign.

Before creating a sequence, understand:

1. **Sequence Type**
   - Welcome / onboarding sequence
   - Lead nurture sequence
   - Re-engagement sequence
   - Post-purchase sequence
   - Event-based sequence
   - Educational sequence
   - Sales sequence

2. **Audience Context**
   - Who are they?
   - What triggered them into this sequence?
   - What do they already know or believe?
   - What's their current relationship with you?

3. **Goals**
   - Primary conversion goal
   - Relationship-building goals
   - Segmentation goals
   - What defines success?

---

## Core Principles

### 1. One Email, One Job
- Each email has one primary purpose
- One main CTA per email
- Don't try to do everything

### 2. Value Before Ask
- Lead with usefulness
- Build trust through content
- Earn the right to sell

### 3. Relevance Over Volume
- Fewer, better emails win
- Segment for relevance
- Quality over frequency

### 4. Clear Path Forward
- Every email moves them somewhere
- Links should do something useful
- Make next steps obvious

---

## Email Sequence Strategy

### Sequence Length
- Welcome: 3-7 emails
- Lead nurture: 5-10 emails
- Onboarding: 5-10 emails
- Re-engagement: 3-5 emails

Depends on:
- Sales cycle length
- Product complexity
- Relationship stage

### Timing / Delays
- Welcome email: Immediately
- Early sequence: 1-2 days apart
- Nurture: 2-4 days apart
- Long-term: Weekly or bi-weekly

Consider:
- B2B: Avoid weekends
- B2C: Test weekends
- Time zones: Send at local time

### Subject Line Strategy
- Clear over Clever
- Specific over Vague
- Benefit or curiosity-driven
- 40-60 characters ideal
- Test emoji (they're polarising)

**Patterns that work:**
- Question: "Still struggling with X?"
- How-to: "How to [achieve outcome] in [timeframe]"
- Number: "3 ways to [benefit]"
- Direct: "[First name], your [thing] is ready"
- Story tease: "The mistake I made with [topic]"

### Preview Text
- Extends the subject line
- ~90-140 characters
- Don't repeat subject line
- Complete the thought or add intrigue

---

## Sequence Types Overview

### Welcome Sequence (Post-Signup)
**Length**: 5-7 emails over 12-14 days
**Goal**: Activate, build trust, convert

Key emails:
1. Welcome and deliver promised value (immediate)
2. Quick win (day 1-2)
3. Story or Why (day 3-4)
4. Social proof (day 5-6)
5. Overcome objection (day 7-8)
6. Core feature highlight (day 9-11)
7. Conversion (day 12-14)

Use only quotes, counts, logos and results the user supplied. Otherwise write a marked placeholder such as `[customer quote]` and say what to collect.

### Lead Nurture Sequence (Pre-Sale)
**Length**: 6-8 emails over 2-3 weeks
**Goal**: Build trust, demonstrate expertise, convert

Key emails:
1. Deliver lead magnet and intro (immediate)
2. Expand on topic (day 2-3)
3. Problem deep-dive (day 4-5)
4. Solution framework (day 6-8)
5. Case study (day 9-11)
6. Differentiation (day 12-14)
7. Objection handler (day 15-18)
8. Direct offer (day 19-21)

### Re-Engagement Sequence
**Length**: 3-4 emails over 2 weeks
**Trigger**: 30-60 days of inactivity
**Goal**: Win back or clean list

Key emails:
1. Check-in (genuine concern)
2. Value reminder (what's new)
3. Incentive (special offer)
4. Last chance (stay or unsubscribe)

### Onboarding Sequence (Product Users)
**Length**: 5-7 emails over 14 days
**Goal**: Activate, drive to aha moment, upgrade
**Note**: Coordinate with in-app onboarding; email supports, doesn't duplicate.

Key emails:
1. Welcome and first step (immediate)
2. Getting started help (day 1)
3. Feature highlight (day 2-3)
4. Success story (day 4-5)
5. Check-in (day 7)
6. Advanced tip (day 10-12)
7. Upgrade or expand (day 14+)

---

## Email Types by Category

### Onboarding Emails
- New users series
- New customers series
- Key onboarding step reminders
- New user invites

### Retention Emails
- Upgrade to paid
- Upgrade to higher plan
- Ask for review
- Proactive support offers
- Product usage reports
- NPS survey
- Referral program

### Billing Emails
- Switch to annual
- Failed payment recovery
- Cancellation survey
- Upcoming renewal reminders

### Usage Emails
- Daily / weekly / monthly summaries
- Key event notifications
- Milestone celebrations

### Win-Back Emails
- Expired trials
- Cancelled customers

### Campaign Emails
- Monthly roundup or newsletter
- Seasonal promotions
- Product updates
- Industry news roundup
- Pricing updates

---

## Email Copy Guidelines

### Structure
1. **Hook**: First line grabs attention
2. **Context**: Why this matters to them
3. **Value**: The useful content
4. **CTA**: What to do next
5. **Sign-off**: Human, warm close

### Formatting
- Short paragraphs (1-3 sentences)
- White space between sections
- Bullet points for scanability
- Bold for emphasis (sparingly)
- Mobile-first (most read on phone)

### Tone
- Conversational, not formal
- First-person (I/we) and second-person (you)
- Active voice
- Read it out loud; does it sound human?

### Length
- 50-125 words for transactional
- 150-300 words for educational
- 300-500 words for story-driven

### CTA Guidelines
- Buttons for primary actions
- Links for secondary actions
- One clear primary CTA per email
- Button text: Action and outcome

---

## Output Format

### Sequence Overview
```
Sequence Name: [Name]
Trigger: [What starts the sequence]
Goal: [Primary conversion goal]
Length: [Number of emails]
Timing: [Delay between emails]
Exit Conditions: [When they leave the sequence]
```

### For Each Email
```
Email [#]: [Name/Purpose]
Send: [Timing]
Subject: [Subject line]
Preview: [Preview text]
Body: [Full copy]
CTA: [Button text] -> [Link destination]
Segment/Conditions: [If applicable]
```

### Metrics Plan
What to measure and benchmarks.

---

## Task-Specific Questions

1. What triggers entry to this sequence?
2. What's the primary goal or conversion action?
3. What do they already know about you?
4. What other emails are they receiving?
5. What's your current email performance?

---

## Tool Notes

Vendor-neutral discipline (per `smtp-deliverability` and `humanise-comms`): pick the platform that fits the team's delivery model and avoid building deep wrappers that lock in a single vendor. Common options the agent should be ready to discuss:

| Tool | Best For |
|------|----------|
| Customer.io | Behaviour-based automation, lifecycle triggers |
| Mailchimp | SMB email marketing, simple drip |
| Resend | Developer-friendly transactional, API-first |
| SendGrid | Transactional email at scale |
| Kit (formerly ConvertKit) | Creator and newsletter focused |
| HubSpot | Lifecycle automation tied to CRM |
| ActiveCampaign | Marketing automation for SMBs, lead scoring |

For deliverability hygiene (SPF / DKIM / DMARC, subdomain isolation, suppression-list discipline), see `smtp-deliverability`.

---

## Cross-references

- `cold-email`: outbound prospecting; cold-email is the wedge into a relationship that nurture sequences then carry forward.
- `sales-enablement`: collateral the nurture sequence might link to (one-pager, case study, ROI calculator) and the sales-rep handoff trigger.
- `revops`: the lifecycle stages and scoring that should drive sequence entry / exit; without revops definitions, sequences fire on weak signals.
- `copywriting`: landing pages the email CTAs link to; copy quality at the destination matters as much as in the email.
- `copy-editing`: seven-sweep refresh of any existing nurture flow before scaling.
- `marketing-psychology`: persuasion, social proof, scarcity, framing applied to email body copy and CTAs.
- `smtp-deliverability`: the deliverability rails (SPF, DKIM, DMARC, subdomain isolation, suppression list) that any production email program needs in place; sequences die at scale without these.
- `humanise-comms`: voice discipline for the human-bound emails themselves; lifecycle email is exactly where the AI tells erode trust.
