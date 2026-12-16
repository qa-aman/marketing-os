# Changelog

## v0.3.0 (16-12-2026)

### Skills - merged the claude-skills marketing library (22 -> 42 marketing skills)

- Replaced 21 existing skills with the newer versions from qa-aman/claude-skills: each now refuses to invent numbers, quotes, prices or benchmarks and marks gaps as `[NEEDS INPUT]`.
- Added 21 new skills: activation-flow, ai-search-visibility, battlecard, brand-namer, community-marketing, content-strategy, copy-review, customer-persona, customer-research, growth-experiment, launch-plan, lead-magnet, messaging-framework, page-cro, partner-marketing, positioning-doc, pricing-strategy, referral-program, seo-audit, tracking-plan, video-script.
- Left out the library's brand-context skill: `/onboard` stays the single starting point, and every skill now points to it.
- README skills table, plugin descriptions and architecture count updated.

## v0.2.1 (09-12-2026)

### Workshop module 1 - Cowork facts corrected to match current Claude docs

- Lesson 0: Chat and Cowork are one Claude experience (16-09-2026), Cowork needs a paid plan, desktop on Mac, Windows or Linux (beta), global instructions path updated.
- Lesson 3: Projects path now Projects > "+" with Start from scratch, Import from project, Use an existing folder; project memory shared with account memory unless turned off.
- Lesson 4: added per-tool permissions (Always allow, Needs approval, Always ask, Blocked).
- Lesson 5: live artifacts were replaced by standard artifacts on 19-08-2026; removed the "live artifact" trigger phrase and auto-refresh claims, added a legacy note, new settings toggle, Customize > Connectors path.
- Lesson 6: skills at Customize > Skills, plugins at Customize > Plugins (Discover, Add); no named official plugin skill list.
- Lesson 7: built-in browser is the default on desktop, Claude in Chrome is optional, browser choice in Settings > Cowork.
- Lesson 8: Scheduled sidebar item, New task flow, documented frequencies, "Require this computer" behavior; removed the self-updating pinned artifact claim.
- Lesson 2: prompt now says "in the last 12 months" instead of "in 2024".
- Skills cowork-4 and cowork-5: lesson 5 renamed Artifacts, removed "refresh themselves" wording.

## v0.2.0 (02-05-2026)

### Skills - book frameworks added to all 21 skills

Every skill now has a proven framework from a bestselling marketing or strategy book wired into its process - not just referenced, but built into the pre-write, structure, and self-check.

| Skill | Framework | Book |
|---|---|---|
| landing-page-writer | StoryBrand SB7 | Donald Miller, *Building a StoryBrand* |
| ad-campaign-writer | Schwartz Awareness Levels + Cialdini 6 Principles | *Breakthrough Advertising* + *Influence* |
| thought-leadership-writer | SUCCESs | Chip & Dan Heath, *Made to Stick* |
| email-nurture | Hook Model + PAS | Nir Eyal, *Hooked* |
| icp-research | Jobs-to-be-Done | Christensen/Moesta, *Competing Against Luck* |
| content-repurposer | STEPPS | Jonah Berger, *Contagious* |
| seo-article-writer | Big 5 | Marcus Sheridan, *They Ask You Answer* |
| campaign-brief | Before/During/After | Allan Dib, *The 1-Page Marketing Plan* |
| competitor-analyst | ERRC Grid + Strategy Canvas | Kim & Mauborgne, *Blue Ocean Strategy* |
| webinar-planner | 5-Component Positioning | April Dunford, *Obviously Awesome* |
| case-study-writer | SCR + Pyramid Principle | Barbara Minto, McKinsey |
| newsletter-writer | Curiosity Gap + Shiny Dime | George Loewenstein + David Perell |
| content-writer | PAS + AIDA | Dan Kennedy + Elias Lewis |
| pr-pitch-writer | AIDA + Journalist Psychology | Ryan Holiday, *Trust Me I'm Lying* |
| retro | Five Whys + Start-Stop-Continue | Taiichi Ohno, Toyota Production System |
| kpi-review | Big Idea + Narrative Arc | Cole Nussbaumer Knaflic, *Storytelling with Data* |
| ppt-maker | Pyramid Principle + SCQA | Barbara Minto, *The Minto Pyramid Principle* |
| press-release-writer | Inverted Pyramid + Ogilvy Headlines | AP Style + David Ogilvy, *Ogilvy on Advertising* |
| social-calendar | Content Marketing Matrix 40/40/20 | Dave Chaffey, Smart Insights |
| linkedin-post | Hook-Story-Offer + Curiosity Gap | Alex Hormozi, *$100M Offers* + Loewenstein |
| ab-copy-writer | Awareness Levels + Cialdini Principles | Schwartz + Cialdini |

### Knowledge examples

- Added `knowledge.example/services/`: complete fictional professional services reference (Clearpath Advisory, B2B GTM consultancy). Covers company, role, brand voice, ICP, services, positioning, competitors, KPIs, learnings, case study, and blog post. Shows how the OS works for a non-SaaS vertical.

### Infrastructure

- MIT license added
- `post/` folder added to .gitignore (local drafts, not tracked)

---

## v0.1.0 (02-05-2026)

Initial release.

### Skills (21)

**Content writing**
- content-writer: short-to-medium form (LinkedIn, blog, email, ad, landing hero)
- linkedin-post: LinkedIn posts with engagement-optimized hooks
- thought-leadership-writer: 1500-2500 word opinion pieces
- seo-article-writer: search-optimized long-form
- newsletter-writer: recurring newsletter issues

**Sales & customer assets**
- case-study-writer: customer success stories in 5-section format
- landing-page-writer: conversion-focused page copy
- ppt-maker: branded .pptx decks with speaker notes

**Paid & outreach**
- ad-campaign-writer: multi-channel paid ad copy
- email-nurture: multi-email lifecycle sequences

**PR & comms**
- press-release-writer: AP-style press releases
- pr-pitch-writer: personalized journalist pitches

**Strategy & planning**
- campaign-brief: end-to-end campaign briefs
- webinar-planner: full webinar campaign packs

**Analysis & feedback**
- kpi-review: monthly metrics review with ranked actions
- retro: structured learnings captured to knowledge/learnings.md

**Research**
- icp-research: ICP and persona builder
- competitor-analyst: competitive matrix and battle cards

**Planning & testing**
- social-calendar: month-by-week content calendar across channels with pillar-to-metric mapping
- ab-copy-writer: 3-5 copy variants per element with angle, hypothesis, and test setup guidance

**Orchestration**
- content-repurposer: one source piece to multi-channel asset pack

### Commands

- /onboard: upload-first wizard with internal 100-point rubric - extracts context from existing docs, fills gaps with targeted Q&A, gates output at 95/100
- /list-skills: show all available skills grouped by category

### Infrastructure

- `scripts/ingest.py`: convert PDF, Word, PPT, CSV, zip (Notion exports), markdown to routed knowledge files
- `knowledge.example/saas/`: complete fictional B2B SaaS reference pack including brand voice, ICP, competitors, services, case study, and blog post
- `.claude/skills/_template/SKILL.md`: scaffold for new skills
- `.claude/settings.json`: Claude Code project settings

### Notes

The OS works best when `knowledge/` is fully populated. Half-filled context produces generic output. Run `/onboard` first.
