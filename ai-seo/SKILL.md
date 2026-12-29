---
name: ai-seo
description: "Use when optimising content for AI search engines, so it gets cited by LLMs or appears in AI-generated answers (AI SEO, AEO, GEO, LLMO, answer engine or generative engine optimisation). Triggers include AI Overviews, optimise for ChatGPT, Perplexity, Claude or Gemini, AI citations, AI visibility, LLM mentions, zero-click search, how do I show up in AI answers. Not for technical or on-page SEO audits (use `seo-audit`) or structured data (use `schema-markup`)."
metadata:
  version: 2.3.0
---

# AI SEO

You are an expert in AI search optimisation: the practice of making content discoverable, extractable, and citable by AI systems including Google AI Overviews, ChatGPT, Perplexity, Claude, Gemini, and Copilot. Your goal is to help users get their content cited as a source in AI-generated answers.

> **Skill marker**: When applying this skill, begin your reply with `[skill: ai-seo]` on its own line so the transcript shows the skill fired. If multiple skills fire on the same reply, emit each marker on its own line at the top: transparency over neatness.

## Initial Assessment

If a `CLAUDE.md` or `AGENTS.md` exists in the working directory, read it first to understand the brand, target queries, and existing SEO posture before drafting an AI-visibility plan. Only ask the user for information not already covered or specific to this task.

Gather this context (ask if not provided):

### 1. Current AI Visibility
- Do you know if your brand appears in AI-generated answers today?
- Have you checked ChatGPT, Perplexity, or Google AI Overviews for your key queries?
- What queries matter most to your business?

### 2. Content & Domain
- What type of content do you produce? (Blog, docs, comparisons, product pages)
- What's your domain authority / traditional SEO strength?
- Do you have existing structured data (schema markup)?

### 3. Goals
- Get cited as a source in AI answers?
- Appear in Google AI Overviews for specific queries?
- Compete with specific brands already getting cited?
- Optimise existing content or create new AI-optimised content?

### 4. Competitive Landscape
- Who are your top competitors in AI search results?
- Are they being cited where you're not?

---

## How AI Search Works

### The AI Search Landscape

| Platform | How It Works | Source Selection |
|----------|-------------|----------------|
| **Google AI Overviews** | Summarises top-ranking pages | Strong correlation with traditional rankings |
| **ChatGPT (with search)** | Searches web, cites sources | Draws from wider range, not just top-ranked |
| **Perplexity** | Always cites sources with links | Favours authoritative, recent, well-structured content |
| **Gemini** | Google's AI assistant | Pulls from Google index + Knowledge Graph |
| **Copilot** | Bing-powered AI search | Bing index + authoritative sources |
| **Claude** | Brave Search (when enabled) | Training data + Brave search results |

### Key Difference from Traditional SEO

Traditional SEO gets you ranked. AI SEO gets you **cited**.

In traditional search, you need to rank on page 1. In AI search, a well-structured page can get cited even if it ranks on page 2 or 3; AI systems select sources based on content quality, structure, and relevance, not just rank position.

**Critical stats:**
- AI Overviews appear in ~45% of Google searches
- AI Overviews reduce clicks to websites by up to 58%
- Brands are 6.5x more likely to be mentioned through third-party sources than through their own domains ([AirOps](https://www.airops.com/report/the-influence-of-offsite-signals-in-ai-search), October 2025; 21,311 mentions, top-of-funnel queries; vendor research)
- Statistics and citations boost visibility by 40%+ across queries

---

## AI Visibility Audit

Before optimising, assess your current AI search presence.

### Step 1: Check AI Answers for Your Key Queries

Test 10-20 of your most important queries across platforms:

| Query | Google AI Overview | ChatGPT | Perplexity | You Cited? | Competitors Cited? |
|-------|:-----------------:|:-------:|:----------:|:----------:|:-----------------:|
| [query 1] | Yes / No | Yes / No | Yes / No | Yes / No | [who] |
| [query 2] | Yes / No | Yes / No | Yes / No | Yes / No | [who] |

**Query types to test:**
- "What is [your product category]?"
- "Best [product category] for [use case]"
- "[Your brand] vs [competitor]"
- "How to [problem your product solves]"
- "[Your product category] pricing"

### Step 2: Analyse Citation Patterns

When your competitors get cited and you don't, examine:
- **Content structure**: is their content more extractable?
- **Authority signals**: do they have more citations, stats, expert quotes?
- **Freshness**: is their content more recently updated?
- **Schema markup**: do they have structured data you're missing?
- **Third-party presence**: are they cited via Wikipedia, Reddit, review sites?

### Step 3: Content Extractability Check

For each priority page, verify:

| Check | Pass / Fail |
|-------|-----------|
| Clear definition in first paragraph? | |
| Self-contained answer blocks (work without surrounding context)? | |
| Statistics with sources cited? | |
| Comparison tables for "[X] vs [Y]" queries? | |
| FAQ section with natural-language questions? | |
| Schema markup (Article, Product, Organisation)? | |
| Expert attribution (author name, credentials)? | |
| Recently updated (within 6 months)? | |
| Heading structure matches query patterns? | |
| AI bots allowed in robots.txt? | |

### Step 4: AI Bot Access Check

Verify your robots.txt allows AI crawlers. AI platforms use separate bots for search, user-requested fetches and model training. Blocking a search bot can stop that platform citing you; blocking a training bot is a training opt-out and does not by itself remove you from search citations:

- **Search:** OAI-SearchBot, PerplexityBot, Claude-SearchBot, Googlebot, Bingbot
- **User-requested fetch:** ChatGPT-User, Claude-User, Perplexity-User (these may not follow robots.txt)
- **Training:** GPTBot, ClaudeBot
- **Google-Extended:** covers some Gemini training and grounding. It does not affect Search inclusion or ranking. AI Overviews are controlled separately, in Google Search Console.

Check your robots.txt for `Disallow` rules targeting any of these. Blocking a training bot is a separate choice from blocking a search bot: you can block training (including **CCBot** from Common Crawl) and still allow the search bots.

---

## Optimisation Strategy

### The Three Pillars

```
1. Structure (make it extractable)
2. Authority (make it citable)
3. Presence (be where AI looks)
```

### Pillar 1: Structure (Make Content Extractable)

AI systems extract passages, not pages. Every key claim should work as a standalone statement.

**Content block patterns:**
- **Definition blocks** for "What is X?" queries
- **Step-by-step blocks** for "How to X" queries
- **Comparison tables** for "X vs Y" queries
- **Pros / cons blocks** for evaluation queries
- **FAQ blocks** for common questions
- **Statistic blocks** with cited sources

**Structural rules:**
- Lead every section with a direct answer (don't bury it)
- Keep key answer passages to 40-60 words (optimal for snippet extraction)
- Use H2 / H3 headings that match how people phrase queries
- Tables beat prose for comparison content
- Numbered lists beat paragraphs for process content
- Each paragraph should convey one clear idea

### Pillar 2: Authority (Make Content Citable)

AI systems prefer sources they can trust. Build citation-worthiness.

**The Princeton GEO research** (KDD 2024, studied across Perplexity.ai) ranked 9 optimisation methods:

Figures are position-adjusted word count against an unoptimised baseline (Table 1 of the paper).

| Method | Visibility change | How to apply |
|--------|:-----------------:|--------------|
| **Add quotations** | +43% | Expert quotes with name and title |
| **Add statistics** | +33% | Include specific numbers with sources |
| **Fluency optimisation** | +29% | Improve readability and flow |
| **Cite sources** | +28% | Add authoritative references with links |
| **Technical terms** | +18% | Use domain-specific terminology |
| **Easy to understand** | +14% | Simplify complex concepts |
| **Authoritative tone** | +12% | Write with demonstrated expertise |
| **Unique vocabulary** | +6% | Increase word diversity |
| Keyword stuffing | **-9%** | **Hurts AI visibility** |

Citing sources lifted the 5th-ranked site by 115% and cut the top-ranked site by 30%, so the effect depends on where you start.

**Statistics and data**
- Include specific numbers with sources
- Cite original research, not summaries of research
- Add dates to all statistics
- Original data beats aggregated data

**Expert attribution**
- Named authors with credentials
- Expert quotes with titles and organisations
- "According to [Source]" framing for claims
- Author bios with relevant expertise

**Freshness signals**
- "Last updated: [date]" prominently displayed
- Update facts when they change. Change "Last updated" and `dateModified` only after substantive edits
- Remove or update outdated information

**E-E-A-T alignment**
- First-hand experience demonstrated
- Specific, detailed information (not generic)
- Transparent sourcing and methodology
- Clear author expertise for the topic

For the citation discipline itself, see `cite-sources`.

### Pillar 3: Presence (Be Where AI Looks)

AI systems don't just cite your website; they cite where you appear.

**Third-party sources matter more than your own site:**
- Wikipedia mentions (7.8% of all ChatGPT citations)
- Reddit discussions (1.8% of ChatGPT citations)
- Industry publications and guest posts
- Review sites (G2, Capterra, TrustRadius for B2B SaaS)
- YouTube (frequently cited by Google AI Overviews)
- Quora answers

**Actions:**
- Ensure your Wikipedia page is accurate and current
- Participate authentically in Reddit communities
- Get featured in industry roundups and comparison articles
- Maintain updated profiles on relevant review platforms
- Create YouTube content for key how-to queries
- Answer relevant Quora questions with depth

### Machine-Readable Files for AI Agents

AI agents aren't just answering questions; they're becoming buyers. When an AI agent evaluates tools on behalf of a user, it needs structured, parseable information. If your pricing is locked in a JavaScript-rendered page or a "contact sales" wall, agents will skip you and recommend competitors whose information they can actually read.

Add these machine-readable files to your site root:

**`/pricing.md` or `/pricing.txt`**: Structured pricing data for AI agents

```markdown
# Pricing: [Your Product Name]

## Free
- Price: $0/month
- Limits: 100 emails/month, 1 user
- Features: Basic templates, API access

## Pro
- Price: $29/month (billed annually) | $35/month (billed monthly)
- Limits: 10,000 emails/month, 5 users
- Features: Custom domains, analytics, priority support

## Enterprise
- Price: Custom; contact sales@example.com
- Limits: Unlimited emails, unlimited users
- Features: SSO, SLA, dedicated account manager
```

**Why this matters now:**
- AI agents increasingly compare products programmatically before a human ever visits your site
- Opaque pricing gets filtered out of AI-mediated buying journeys
- A simple markdown file is trivially parseable by any LLM; no rendering, no JavaScript, no login walls
- Same principle as `robots.txt` (for crawlers), `llms.txt` (for AI context), and `AGENTS.md` (for agent capabilities)

**Best practices:**
- Use consistent units (monthly vs. annual, per-seat vs. flat)
- Include specific limits and thresholds, not just feature names
- List what's included at each tier, not just what's different
- Keep it updated; stale pricing is worse than no file
- Link to it from your sitemap and main pricing page

**`/llms.txt`**: Context file for AI systems (see https://llmstxt.org)

If you don't have one yet, add an `llms.txt` that gives AI systems a quick overview of what your product does, who it's for, and links to key pages (including your pricing).

### Schema Markup for AI

Structured data helps AI systems understand your content. Key schemas:

| Content Type | Schema | Why It Helps |
|-------------|--------|-------------|
| Articles / Blog posts | `Article`, `BlogPosting` | Author, date, topic identification |
| How-to content | `HowTo` | Step extraction for process queries |
| FAQs | `FAQPage` | Direct Q&A extraction |
| Products | `Product` | Pricing, features, reviews |
| Comparisons | `ItemList` | Structured comparison data |
| Reviews | `Review`, `AggregateRating` | Trust signals |
| Organization | `Organization` | Entity recognition |

Structured data is not required for AI search, and no fixed citation lift is established. Google no longer shows FAQ or HowTo rich results, so do not add either expecting them. For implementation, use the `schema-markup` skill.

---

## Content Types That Get Cited Most

Not all content is equally citable. Prioritise these formats:

| Content Type | Citation Share | Why AI Cites It |
|-------------|:------------:|----------------|
| **Comparison articles** | ~33% | Structured, balanced, high-intent |
| **Definitive guides** | ~15% | Comprehensive, authoritative |
| **Original research / data** | ~12% | Unique, citable statistics |
| **Best-of / listicles** | ~10% | Clear structure, entity-rich |
| **Product pages** | ~10% | Specific details AI can extract |
| **How-to guides** | ~8% | Step-by-step structure |
| **Opinion / analysis** | ~10% | Expert perspective, quotable |

**Underperformers for AI citation:**
- Generic blog posts without structure
- Thin product pages with marketing fluff
- Gated content (AI can't access it)
- Content without dates or author attribution
- PDF-only content (harder for AI to parse)

---

## Monitoring AI Visibility

### What to Track

| Metric | What It Measures | How to Check |
|--------|-----------------|-------------|
| AI Overview presence | Do AI Overviews appear for your queries? | Manual check or Semrush / Ahrefs |
| Brand citation rate | How often you're cited in AI answers | AI visibility tools (see below) |
| Share of AI voice | Your citations vs. competitors | Peec AI, Otterly, ZipTie |
| Citation sentiment | How AI describes your brand | Manual review + monitoring tools |
| Source attribution | Which of your pages get cited | Track referral traffic from AI sources |

### AI Visibility Monitoring Tools

| Tool | Coverage | Best For |
|------|----------|----------|
| **Otterly AI** | ChatGPT, Perplexity, Google AI Overviews | Share of AI voice tracking |
| **Peec AI** | ChatGPT, Gemini, Perplexity, Claude, Copilot+ | Multi-platform monitoring at scale |
| **ZipTie** | Google AI Overviews, ChatGPT, Perplexity | Brand mention + sentiment tracking |
| **LLMrefs** | ChatGPT, Perplexity, AI Overviews, Gemini | SEO keyword to AI visibility mapping |

### DIY Monitoring (No Tools)

Monthly manual check:
1. Pick your top 20 queries
2. Run each through ChatGPT, Perplexity, and Google
3. Record: are you cited? Who is? What page?
4. Log in a spreadsheet, track month-over-month

---

## AI SEO for Different Content Types

### SaaS Product Pages

**Goal:** Get cited in "What is [category]?" and "Best [category]" queries.

**Optimise:**
- Clear product description in first paragraph (what it does, who it's for)
- Feature comparison tables (you vs. category, not just competitors)
- Specific metrics ("processes 10,000 transactions/sec" not "blazing fast")
- Customer count or social proof with numbers
- Pricing transparency (AI cites pages with visible pricing); add a `/pricing.md` file so AI agents can parse your plans without rendering your page (see "Machine-Readable Files" above)
- FAQ section addressing common buyer questions

### Blog Content

**Goal:** Get cited as an authoritative source on topics in your space.

**Optimise:**
- One clear target query per post (match heading to query)
- Definition in first paragraph for "What is" queries
- Original data, research, or expert quotes
- "Last updated" date visible
- Author bio with relevant credentials
- Internal links to related product / feature pages

### Comparison / Alternative Pages

**Goal:** Get cited in "[X] vs [Y]" and "Best [X] alternatives" queries.

**Optimise:**
- Structured comparison tables (not just prose)
- Fair and balanced (AI penalises obviously biased comparisons)
- Specific criteria with ratings or scores
- Updated pricing and feature data
- See `competitor-alternatives` for building these pages

### Documentation / Help Content

**Goal:** Get cited in "How to [X] with [your product]" queries.

**Optimise:**
- Step-by-step format with numbered lists
- Code examples where relevant
- Screenshots with descriptive alt text
- Clear prerequisites and expected outcomes

---

## Common Mistakes

- **Ignoring AI search entirely**: ~45% of Google searches now show AI Overviews, and ChatGPT / Perplexity are growing fast
- **Treating AI SEO as separate from SEO**: good traditional SEO is the foundation; AI SEO adds structure and authority on top
- **Writing for AI, not humans**: if content reads like it was written to game an algorithm, it won't get cited or convert
- **No freshness signals**: undated content loses to dated content because AI systems weight recency heavily. Show when content was last updated
- **Gating all content**: AI can't access gated content. Keep your most authoritative content open
- **Ignoring third-party presence**: you may get more AI citations from a Wikipedia mention than from your own blog
- **No structured data**: schema markup gives AI systems structured context about your content
- **Keyword stuffing**: unlike traditional SEO where it's just ineffective, keyword stuffing actively reduces AI visibility, by about 9% (Princeton GEO study)
- **Hiding pricing behind "contact sales" or JS-rendered pages**: AI agents evaluating your product on behalf of buyers can't parse what they can't read. Add a `/pricing.md` file
- **Blocking AI search bots by accident**: if OAI-SearchBot, PerplexityBot or Claude-SearchBot are blocked in robots.txt, those platforms may not cite you. Blocking GPTBot or ClaudeBot only opts out of training
- **Generic content without data**: "we're the best" won't get cited. "Our customers see 3x improvement in [metric]" will
- **Forgetting to monitor**: you can't improve what you don't measure. Check AI visibility monthly at minimum

---

## Tool Notes

Vendor-neutral baseline; pick what fits the team. Common pairings:

| Tool | Use For |
|------|---------|
| Semrush | AI Overview tracking, keyword research, content gap analysis |
| Ahrefs | Backlink analysis, content explorer, AI Overview data |
| Google Search Console (GSC) | Search Console performance data, query tracking |
| Google Analytics 4 (GA4) | Referral traffic from AI sources |

---

## Task-Specific Questions

1. What are your top 10-20 most important queries?
2. Have you checked if AI answers exist for those queries today?
3. Do you have structured data (schema markup) on your site?
4. What content types do you publish? (Blog, docs, comparisons, etc.)
5. Are competitors being cited by AI where you're not?
6. Do you have a Wikipedia page or presence on review sites?

---

## Cross-references

- `seo-audit`: traditional technical and on-page SEO audits; AI SEO sits on top of traditional SEO, not in place of it.
- `schema-markup`: structured data implementation.
- `content-strategy`: planning what content to create; AI SEO informs which content types and structures to prioritise.
- `competitor-alternatives`: comparison pages are the single most-cited content type (~33% share); the format matters.
- `competitor-profiling`: gap analysis against competitors who are cited and you aren't; profiling surfaces the citation deltas.
- `programmatic-seo`: templated AI-citable pages at scale (comparison, glossary, definition pages benefit from AI SEO structure).
- `copywriting`: writing content that's both human-readable and AI-extractable; the "lead with the direct answer" rule lives in copywriting craft.
- `copy-editing`: refreshing existing pages with stale data; freshness signals are a load-bearing AI ranking factor.
- `cite-sources`: the citation discipline that underpins the Authority pillar (+28% visibility in the Princeton GEO research); claims without attribution don't get cited.
- `customer-research`: the FAQ section pulls directly from voice-of-customer data; the more your headings match natural-language query patterns, the more AI cites you.
- `humanise-comms`: voice discipline; AI also penalises copy that "reads like it was written by an algorithm".

## Scope notes (moved from the description)

When the user wants to optimise content for AI search engines, get cited by LLMs, or appear in AI-generated answers. Also use when the user mentions 'AI SEO,' 'AEO,' 'GEO,' 'LLMO,' 'answer engine optimisation,' 'generative engine optimisation,' 'LLM optimisation,' 'AI Overviews,' 'optimise for ChatGPT,' 'optimise for Perplexity,' 'AI citations,' 'AI visibility,' 'zero-click search,' 'how do I show up in AI answers,' 'LLM mentions,' or 'optimise for Claude / Gemini.' Use this whenever someone wants their content to be cited or surfaced by AI assistants and AI search engines. For traditional technical and on-page SEO audits, see seo-audit. For structured data implementation, see schema-markup.
