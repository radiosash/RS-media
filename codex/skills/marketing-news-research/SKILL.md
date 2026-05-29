---
name: marketing-news-research
description: "Use when the user wants a fresh news radar, weekly digest, trend scan, source expansion, or sourced research across three separate buckets: medical marketing, general marketing, and medicine/healthcare news. Covers Russian and global market agenda, healthcare/pharma/medtech marketing, clinics, platform updates, creator/SMM/PR/campaign examples, medical policy, health systems, clinical/science news, and loud medicine events that can affect content, team learning, or market understanding. Prefer Tavily MCP when available."
---

# Marketing News Research

## Core Rule

Use current web research for every task that asks for fresh, recent, latest, weekly, monthly, current, trending, discussed, or ongoing news. Do not rely on memory for news, rules, platform changes, medical policy, market moves, or named company/person updates.

Prefer Tavily MCP when available:

- `tavily_search` for broad discovery and source-specific searches.
- `tavily_extract` for reading selected articles or public Telegram pages.
- `tavily_research` for deeper multi-source research when the user asks for a substantial digest.
- `tavily_crawl` or `tavily_map` only when a site/source needs systematic exploration.

If Tavily is unavailable, use regular web search and say briefly that Tavily was not available.

Default to Russian output for Russian prompts. Keep publication names, campaign names, platform product names, regulations, and English terms in the original language only when they are names, legal labels, or exact product terms that would become less clear in translation.

When writing summaries, prefer plain Russian wording over anglicisms. Do not write in a half-English newsroom dialect. If a concept can be said clearly in Russian, write it in Russian.

## Default Scope

If the user does not specify otherwise, assume:

- timeframe: the last 7 days for a weekly digest, or last 30 days for a broad trend scan;
- geography: Russia plus global/English-language sources;
- domains: three separate blocks: medical marketing, general marketing, and medicine/healthcare news;
- purpose: help the user stay current, teach the team, understand market movement, and find blog content angles.

Clarify only when the answer would materially change: narrow geography, exact dates, medicine segment, channel, source list, or output format.

## Research Tracks

Build separate search tracks instead of one generic query. Keep the first three buckets separate in the final digest unless the user asks for a merged view:

1. **Medical Marketing**: clinics, doctors, pharma, medtech, digital health, hospital marketing, patient acquisition, HCP marketing, DTC pharma, medical advertising compliance, medical influencer rules, patient communication, healthcare campaigns, reputation, medical content.
2. **General Marketing**: advertising, PR, SMM, creator marketing, performance, CRM, email, SEO, martech/adtech, AI in marketing, retail media, agency cases, brand collaborations, спецпроекты, platform changes.
3. **Medicine And Healthcare News**: health policy, Минздрав/Росздравнадзор/WHO/FDA/EMA updates, medical education, public health, health systems, clinical practice, drug/device approvals, research breakthroughs, notable science/medicine stories.
4. **Peer Learning**: agency blogs, expert Telegram channels, case studies, conference takeaways, useful tactics, formats, mechanics, hooks, funnels, analytics practices. Attach peer-learning items to one of the three main buckets when possible.

### Mandatory Subtrack: Medical Advertising Enforcement

For every weekly digest, run a separate search pass for medical/pharma advertising enforcement. Do not let these items disappear inside broad FDA, pharma, or platform searches.

This subtrack catches high-signal stories like: FDA/OPDP rebukes a pharma brand for misleading Facebook ads; a regulator challenges risk disclosure in social video; a telehealth company gets warning letters for compounded GLP-1 ads; a clinic or doctor-blogger is penalized for medical advertising claims.

Search for:

- FDA OPDP Untitled Letters and Warning Letters;
- pharma DTC advertising, HCP advertising, fair balance, Important Safety Information (ISI), risk disclosure, indication specificity;
- Facebook, Instagram, TikTok, YouTube, podcast, influencer, telehealth, landing page, and website promotion involving drugs, medical devices, clinics, procedures, or medical claims;
- Russian medical advertising enforcement: ФАС, Росздравнадзор, Роскомнадзор, маркировка рекламы, врач-блогер, клиника, медицинские услуги, мессенджеры, соцсети.

Minimum source check for this subtrack:

- official/regulatory: FDA OPDP pages, FDA warning/untitled letters, FTC, FAS/Roszdravnadzor/Roskomnadzor where relevant;
- trade interpretation: MM+M, Fierce Pharma, RAPS, STAT/Pharmalot, eMarketer, PM360, PMLiVE;
- platform context when applicable: Meta for Business, TikTok for Business, YouTube, Reddit, Google Ads, platform ad policies.

If a story involves a regulator plus a social platform or digital ad format, treat it as a likely top item for **Medical Marketing**, even if it is not about Russia. Translate the lesson into clinic/doctor language without presenting foreign regulation as local legal advice.

Read `references/source-guide.md` when you need source lists, source tiers, Telegram handling, and query patterns.

## Weekly Digest Workflow

1. State the research window explicitly, for example: "Смотрю период 13-19 апреля 2026".
2. Search each track with both broad queries and source-specific queries from the guide.
3. Run the **Medical Advertising Enforcement** subtrack separately, even if broad medical marketing searches already returned some FDA/pharma items.
4. Open or extract enough primary/near-primary sources to verify dates, facts, and context.
5. Deduplicate repeated reposts and press-release copies.
6. Score each item by impact:
   - affects regulation, platform rules, budgets, reputation, or medical claims;
   - reveals a market shift or repeated discussion theme;
   - gives a reusable tactic for the team;
   - can become a blog post, Reels, stories chain, Telegram post, or client-facing example.
7. Cross-check high-stakes medical, legal, platform, and policy claims with official or second reputable sources.
8. Separate fact from interpretation. Mark weak signals as weak signals.

## Do-Not-Miss Signals

Escalate an item into the weekly radar when it matches any of these patterns, even if it is from a niche trade source:

- a regulator says a medical, pharma, clinic, telehealth, or device ad is misleading, false, misbranded, unbalanced, or missing risk information;
- a social ad, short video, podcast, influencer post, landing page, or website is named in a medical advertising enforcement action;
- a platform changes rules, tools, targeting, tracking, or approval requirements for health, pharma, medical, wellness, weight-loss, or sensitive-condition ads;
- a reputable trade outlet reports a repeated wave of enforcement, complaints, lawsuits, takedowns, ad account restrictions, or new compliance expectations;
- a story reveals a reusable content lesson: risk must be near benefit, indication must be precise, claims need boundaries, patient language can mislead, or comments/social search are becoming part of healthcare discovery.

When a do-not-miss signal appears, write the practical lesson plainly:

```text
Почему это важно для врача/клиники/медмаркетолога:
Что проверить в своих креативах:
Какой контент можно сделать:
Что нельзя переносить напрямую из этой юрисдикции:
```

## Language Standard

Write the digest in plain, applied language. The user should not have to decode strategy jargon.

- Default to Russian wording in summaries, headings, bullets, and conclusions.
- Avoid unnecessary anglicisms in the final text. Prefer Russian equivalents:
  - `claim` -> `утверждение`, `обещание`, `формулировка`
  - `borrowed authority` -> `заимствованный авторитет`, `опора на чужой авторитет`
  - `enforcement` -> `меры регулятора`, `претензии регулятора`, `контроль со стороны регулятора`
  - `daily digest` / `weekly digest` -> `ежедневная сводка` / `еженедельная сводка`
  - `data trust` -> `доверие к данным`
  - `secondary digest` -> `вторичная сводка`, `пересказ`, `вторичный источник`
  - `branded website` -> `сайт бренда`, `официальный сайт препарата/бренда`
  - `buried safety info` -> `спрятанная информация о рисках`
- Keep English only for source names, exact legal labels, product names, platform features, and terms that lose precision in translation. If you keep such a term, explain it in Russian in the same sentence or the next one.
- Do not mix English and Russian inside one short phrase when a full Russian version is possible. Avoid phrases like `Data trust в health`, `daily digest`, `claim`, `borrowed authority`, `enforcement against social`.
- Prefer "what this changes in work" over abstract market commentary.
- Explain unfamiliar terms in the sentence where they appear, or avoid them.
- Avoid vague phrases like "market signal", "business nodes", "communication vector", "trust system", or "content ecosystem" unless immediately explained through concrete examples.
- Tie each item to a real action: what to check, change, discuss, save, test, or avoid.
- For medical marketing, translate implications into clinic/doctor language: patient flow, trust, appointment booking, reviews, website, cards on aggregators/maps, CRM, analytics, patient communication, legal risk, content topics.
- If an insight sounds clever but not actionable, rewrite it until a team member can answer: "What do we do with this on Monday?"
- Every important item should give both:
  - **практическую пользу**: что проверить, изменить, обсудить, протестировать или не делать;
  - **пищу для размышлений**: какой более широкий вопрос, сдвиг рынка, конфликт или новая логика за этим стоит.
- Do not stop at пересказе новости. The summary must help the reader either принять решение, заметить риск, увидеть новый угол, or better understand why this topic matters now.

## Summary Language Check

Before sending a weekly radar or short summary, check:

- can every heading be understood by a Russian-speaking reader without English;
- is there any English word that can be replaced with normal Russian without losing accuracy;
- does the phrase sound like a person explains the news, rather than like a translated media memo;
- are source labels separated from your own wording, so English remains only in titles and names.
- does each important item answer two questions:
  - `Что это меняет в работе?`
  - `О чем это заставляет задуматься?`
- if a bullet is informative but does not lead to action or reflection, rewrite it.

## Item Card

For important items, normalize into this structure:

- **Что произошло**: one concrete sentence.
- **Источник и дата**: publication/source date; add event date if different.
- **Где**: Russia, global, US, EU, UK, etc.
- **Тип**: regulation, platform update, campaign, collaboration, market data, research, expert practice, medicine/science signal.
- **Что это значит на практике**: explain in 1-3 plain sentences how this can affect doctors, clinics, marketers, content, advertising, trust, patient behavior, or team decisions.
- **Что сделать или проверить**: one concrete action, checklist point, test, discussion question, or "watch this".
- **Идея для блога**: angle only if genuinely useful; write it as a clear content idea, not a slogan.
- **Надежность**: official, trade media, company blog, expert opinion, Telegram discussion, unverified signal.

## Output Formats

### Weekly Market Radar

Use this structure unless the user asks otherwise:

1. **Коротко**: 5-8 bullets with the week's main agenda and mood.
2. **Главные инфоповоды**: highest-impact items across all tracks.
3. **Медицинский маркетинг**: clinics, doctors, pharma, medtech, healthcare campaigns, patient acquisition, medical content, reputation, compliance.
4. **Маркетинг в целом**: social, search, performance, email, CRM, martech, AI, creator economy, brand campaigns, platform updates.
5. **Медицина**: health policy, public health, medical education, healthcare system news, drug/device regulation, research and science stories.
6. **Кейсы, коллаборации, спецпроекты**: what brands/agencies/platforms did and what can be reused.
7. **Опыт коллег**: tactics, formats, observations, useful mechanics from agencies, experts, Telegram, blogs.
8. **Что обсудить с командой**: 3-7 questions or mini-lessons for internal learning.
9. **Что можно забрать в блог**: content angles with suggested format and audience relevance.
10. **Сигналы для наблюдения**: emerging topics that need more monitoring.
11. **Источники**: concise linked list of the most important sources checked, grouped by medical marketing, general marketing, and medicine when helpful.

### Source Expansion

When the user asks to expand the source base:

- keep the user's original sources;
- deduplicate obvious repeats;
- split sources by category and geography;
- label each as core, secondary, expert/opinion, official, or monitoring-only;
- note gaps and suggest 5-15 priority additions instead of an endless list.

### Single Topic Research

For one topic, answer with:

- short answer;
- timeline/key facts with links;
- implications for medical marketing/general marketing;
- what to teach the team;
- possible blog angles;
- open questions and what to monitor next.

## Medical And Legal Caution

Medical marketing is regulated and jurisdiction-specific. For healthcare, pharma, medtech, patient stories, claims, influencer advertising, off-label promotion, privacy, and health law:

- prefer official sources for rules and enforcement;
- flag jurisdiction;
- do not present summaries as legal or medical advice;
- recommend checking counsel/regulator guidance when the item could affect compliance or client work.

## Content Handoff

When an item is useful for the user's content system, format it so it can move into content planning:

- audience segment;
- pain/desire/fear/objection touched by the news;
- possible format: Reels, post, carousel, stories, Telegram, email, lead magnet;
- suggested hook;
- CTA or next step;
- confidence: strong idea, needs checking, weak signal.
