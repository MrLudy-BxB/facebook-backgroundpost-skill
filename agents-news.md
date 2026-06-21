# Agent News-To-Post Runbook

Use this when an agent needs to find current stock, investment, market, or business news and turn the best story into a Facebook text post with a short hook and supporting comment parts.

This runbook covers the content planning stage only. Use `facebook-textpost.md` for the actual Facebook posting workflow.

## Goal

Find one timely, interesting, investor-relevant news story and convert it into:

- A short main Facebook post hook.
- One or more comment parts that explain the story.
- A clear reason why this story was chosen over other candidates.

## Required Inputs

- Date/time context: `[TODAY_OR_TARGET_DATE]`
- Target audience: `[AUDIENCE]`
- Topic scope: `[STOCKS_INVESTING_MARKETS_CRYPTO_COMMODITIES_ETC]`
- Language: `[LANGUAGE]`
- Tone: `[TONE]`
- Source preference: `[OFFICIAL_REUTERS_AP_BLOOMBERG_CNBC_LOCAL_ETC]`
- Number of sub-agents to use: `[SUB_AGENT_COUNT]`
- Facebook background override: `[ONLY_IF_USER_EXPLICITLY_REQUESTS_NO_BACKGROUND]`
- Source links included in final post: `[YES_OR_NO]`

## Sub-Agent Research Flow

Use sub-agents when the user asks for agents, parallel research, or a broad scan. Give each sub-agent a distinct research lane so their work does not duplicate.

Recommended five-agent split:

1. U.S. stock market and index setup.
2. Macro, rates, inflation, central banks, bonds, and currencies.
3. Technology, AI, semiconductors, and mega-cap stocks.
4. Global markets outside the U.S., including Asia and Europe.
5. Commodities, oil, gold, crypto, and alternative assets.

Each sub-agent should return:

- 2-3 notable stories.
- Source name and URL for each story.
- Confirmed facts.
- Inference or market interpretation clearly marked as inference.
- One best story recommendation.
- Why it would make a good Facebook post.

## Parent Agent Duties

The parent agent must not simply pick the first returned story. Compare the candidates.

Evaluate each candidate by:

- Timeliness: Is it actually relevant to `[TODAY_OR_TARGET_DATE]`?
- Market relevance: Does it affect stocks, rates, inflation, commodities, sectors, or investor behavior?
- Shareability: Can a normal Facebook reader understand it quickly?
- Breadth: Does it connect multiple assets, sectors, or investor decisions?
- Evidence quality: Is it supported by reliable sources?
- Risk: Is it too speculative, unverified, or sensational?

Before choosing the final story, verify high-risk claims independently. Examples of high-risk claims:

- Large acquisitions.
- War, sanctions, or geopolitical claims.
- Central bank decisions.
- Earnings surprises.
- Market-moving policy changes.
- Claims involving named public companies or public figures.

## Choosing The News

Pick one main story. Do not turn the post into a generic news roundup unless the user asks for a roundup.

Good story patterns:

- One event that affects many asset classes.
- One company story that signals a bigger sector trend.
- One macro data point that could change rate or market expectations.
- One geopolitical risk that affects oil, inflation, gold, and equities.
- One earnings or guidance story that changes the market narrative.

Avoid weak picks:

- Generic evergreen investing tips.
- Old news presented as today’s news.
- Stories with no clear investor implication.
- Viral but unverified claims.
- Overly technical stories that need too much setup for Facebook.

## Final Selection Output

Before drafting the Facebook post, summarize the selection:

```text
Chosen story:
[STORY_TITLE]

Why this story:
[1-3 sentences explaining why it is the strongest candidate]

Confirmed facts:
- [FACT_1]
- [FACT_2]
- [FACT_3]

Market interpretation:
[Clearly label this as interpretation or analysis, not confirmed fact.]
```

## Turning News Into A Facebook Post

The Facebook post should have:

- Main post hook: very short, readable, attention-grabbing, and suitable for Facebook background mode.
- Comment 1: simple explanation of what happened and why it matters.
- Comment 2: investor impact or market interpretation.
- Comment 3: optional context, risks, sources, or disclaimer.

If the user wants sources excluded, do not include source links in the post or comments. Still use sources internally to avoid unsupported claims.

## Main Hook Rules

The main hook should do one job: make the reader want to continue.

Default for every Facebook text post:

- Draft the hook for background mode.
- Keep it very short and headline-like.
- Lead with the most interesting market implication.
- Avoid stuffing all details into the main post.
- Move supporting details into comments.
- Pick or recommend a relevant background style for the story.
- If the background disappears, shorten the hook.
- Remove low-value lines like `read more in comments` if needed.

Plain text without a background is allowed only when the user explicitly requests no background.

## Background Selection Rules

Choose the background to fit the story, not just because it looks available.

- Market risk, geopolitics, oil, inflation, rates, or recession stories: prefer dark, blue, black, or serious-looking backgrounds.
- Positive earnings, growth, product, AI, or innovation stories: use a cleaner brighter background if available, but keep it professional.
- Gold, commodities, or real assets: prefer warm, gold, dark, or neutral backgrounds if available.
- Crypto or high-volatility stories: prefer bold/dark backgrounds, not playful ones.
- Avoid cute, meme-like, celebratory, or unrelated backgrounds for serious investment posts.
- If no background clearly matches, choose the most neutral professional background.
- Before finalizing the hook, verify the text is readable on the selected background.

Example background hook:

```text
ฮอร์มุซกำลังเขย่าตลาดโลก

ไม่ใช่แค่ข่าวน้ำมัน
```

## Comment Breakdown

Break comments by reader need, not by arbitrary length.

Recommended structure:

Comment 1: What happened and why it matters.

```text
ต่อ: ทำไมนักลงทุนควรสนใจ?

[Explain the event in simple language.]

[Explain the first-order market effect.]
```

Comment 2: Investor implications.

```text
ผลกระทบที่ต้องดู:

- [ASSET_OR_SECTOR_1]
- [ASSET_OR_SECTOR_2]
- [ASSET_OR_SECTOR_3]
```

Comment 3: Personal market read or disclaimer.

```text
มุมมองส่วนตัว:

[Interpretation, scenario, or what to watch next.]

ไม่ใช่คำแนะนำการลงทุน เป็นเพียงบริบทของตลาดเท่านั้น
```

If the story is simple, use only two comments:

- Comment 1: explanation and market impact.
- Comment 2: interpretation and disclaimer.

If the story is complex, use three or more comments:

- Comment 1: what happened.
- Comment 2: why it matters.
- Comment 3: sector or asset impact.
- Comment 4: what to watch next.
- Comment 5: sources, only if requested.

## Language And Tone

For Thai Facebook posts:

- Use clear Thai, not direct translated financial English.
- Prefer short sentences.
- Explain jargon in plain language.
- Keep market interpretation cautious.
- Use `มุมมองส่วนตัว` when giving analysis.
- Use `ไม่ใช่คำแนะนำการลงทุน` when discussing investment implications.

Avoid:

- Overpromising.
- Predicting certainty.
- Panic wording.
- Dense financial jargon.
- Too many numbers in the hook.

## Quality Checklist

Before handing off to the posting runbook, verify:

- The chosen story is current.
- The facts are sourced.
- The interpretation is clearly separate from facts.
- The main hook is short enough for Facebook background mode.
- A relevant background style is selected or recommended.
- The comment parts are ordered logically.
- The post does not include sources if the user asked to exclude them.
- The content does not imply personalized financial advice.
- The final content is ready to paste into `facebook-textpost.md`.

## Handoff To Posting

Prepare the posting fields like this:

```text
Acting profile/page: [PAGE_OR_PROFILE_NAME]
Main post content: [FINAL_HOOK]
Comment part 1: [FINAL_COMMENT_1]
Comment part 2: [FINAL_COMMENT_2]
Additional comment parts: [FINAL_COMMENT_3_IF_ANY]
Background style: [RELEVANT_BACKGROUND_STYLE]
Background override: [ONLY_IF_USER_EXPLICITLY_REQUESTS_NO_BACKGROUND]
Publish confirmation needed before clicking Post: [YES_OR_NO]
```

Then follow `facebook-textpost.md`.
