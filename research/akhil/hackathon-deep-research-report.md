# Madison Avenue Hackathon (Dec 11 2026): what to build on Base44

## 1. The answer

Build **Brand Guard**, a creative agent team for Track 4, "The Creative Department." You give it one brief. It makes ad variants, and it checks each variant against the brand's written rules. For each rule break, it quotes the text that breaks the rule and gives a fix. A human approves each variant, and the tool records the approval. Each approved variant gets a tracked link, so clicks come back as proof that the ad works.

The agents live in an Oasis room, so the same tool also competes for "Best use of Oasis." Record the demo as a 90-second video for "Best Content." Use Sportacle as the first real brand, because it has real written rules and real ad numbers.

The second choice is a publisher AI-bot audit for Track 3. It uses only live data, but it fits fewer judges.

Confidence in the pick is **medium**:
- The pain evidence is medium strength.
- No judge said in public what they reward.
- How to connect Oasis to Base44 is not yet proven.

## 2. Ranked recommendations

### Scoring (1 to 5; higher is better)

| # | Idea | Track | Judge fit | Demo wow | Base44 in 6 h | Pain evidence | Prize stacking | Total |
|---|---|---|---|---|---|---|---|---|
| 1 | **Brand Guard**: brief, variants, rule check, human approval, tracked links, in an Oasis team room | 4 (+1) | 5 | 4 | 4 | 3 | 5 | **21** |
| 2 | **Publisher AI-bot audit and price**: scan any domain's robots.txt for AI crawlers, show allowed and blocked bots, write rules, add Cloudflare stats if a token is given | 3 | 3 | 4 | 5 | 4 | 3 | 19 |
| 3 | **Brief-to-plan buying agent with approval caps and audit log** | 1 | 4 | 3 | 3 | 3 | 4 | 17 |
| 4 | **AI-visibility tracker** (brand mentions in ChatGPT and other answer engines) | 2 | 2 | 2 | 4 | 4 | 2 | 14 |
| 5 | **ChatGPT-ads click-quality checker** | 2 | 2 | 3 | 3 | 3 | 2 | 13 |

Notes on idea 1:
- **Why:** Innervate/NewtonX asked 100 agency leaders. Only 10% say they are fully prepared for brand-safety and legal risk. 27% of write-ins name off-brand output that needs rework, and over a quarter want built-in brand guardrails. One quote: "the review and correction work ... is eating the efficiency gains" (https://www.innervate.com/blog/readiness-paradox-100-agency-leaders-told-what-ai-should-deliver-where-falling-short).
- Marketers trust AI to buy media before they trust it to build brands. Duluth keeps brand voice human. A Canva report says 78% of shoppers prefer ads that people make (https://digiday.com/marketing/the-ai-paradox-marketers-trust-ai-to-buy-media-not-build-brands/). So "a human approves" is the selling point, not a weakness.
- Volume alone is weak. Meta removed its "six creatives per ad set" advice, and diversity beats volume (https://ppc.land/creative-fatigue/, https://searchengineland.com/meta-ads-creative-diversity-485751). Brand Guard therefore scores variety, not count.
- **Judge fit:** Six judges come from content, creators or brands: Daniyal, Bria Han, Aditya, Zuber Seth, Sharon Melzer and Anand Chunduri. This fit is inferred from event-page bios only (https://luma.com/media-hack-nyc). The Oasis founders are ex-Palantir deployed engineers, so they probably reward a real working agent flow over slides (https://speedrun.a16z.com/companies/oasis).
- The approval and audit trail is also what Olyzon sells to buyers. Its CEO says: "The agent does the orchestration. The human keeps the decision." (https://www.martech360.com/news/media-growth/olyzon-launches-its-agentic-orchestration-platform-for-advertising). That gives the tool a link to judge Taylor Nelson's employer.
- **Expected effect:** This idea is the best chance for Overall, Oasis and Content together.
- **Confidence:** medium. **Effort:** medium.

Notes on idea 2:
- **Why:** The pain is strong and measured:
  - Google search referrals to publishers fell about 40% year over year. Small publishers lost 60% over two years (https://www.searchenginejournal.com/google-search-decline-steepened-to-40-yoy-for-publishers-chartbeat/590681/).
  - TollBit counts 1 AI bot visit per 31 human visits in Q4 2025, up from 1 per 200 in Q1 2025 (https://tollbit.com/state-of-the-bots).
  - robots.txt is public. A Base44 backend function can fetch it live, so no data is fake.
- **Weak points:**
  - No publisher said what they would pay. Reddit bloggers describe the loss but name no product (https://www.reddit.com/r/SEO/comments/1u0s845/is_organic_traffic_dead/).
  - A free lookup tool already exists (https://www.5wpr.com/research/publisher-ai-crawler-lookup/).
  - Cloudflare pay-per-crawl is still in closed beta, so the tool can only recommend prices. It cannot bill crawlers (https://developers.cloudflare.com/ai-crawl-control/features/pay-per-crawl/what-is-pay-per-crawl/index.md).
- It fits judge Adam Harder (InPress) best.
- **Confidence:** medium. **Effort:** small.

Notes on idea 3:
- Agencies test agents for planning and small buys, but they do not trust full autonomy. Tinuiti calls agentic buying "a pretty ill-defined one right now" (https://digiday.com/media-buying/media-agencies-test-ai-planning-agents-while-edging-towards-buying-tools/).
- The approval-time pain comes from a second-hand survey that we could not check (https://www.influencers-time.com/ad-ops-bottleneck-data-shows-approvals-not-ai-cost-time/).
- In one day the media inventory must be fake, and the tool would look like a copy of Olyzon.
- **Confidence:** low to medium. **Effort:** large.

Notes on ideas 4 and 5:
- **Idea 4:** The market is crowded. Profound raised $180M at a $1.8B valuation (https://thenextweb.com/news/profound-180m-series-d-ai-answer-engine-optimisation). Peec, Scrunch and AthenaHQ sell for about $95 to $295 a month (https://www.g2.com/compare/peec-ai-vs-scrunch-ai).
- **Idea 5:** This idea has the sharpest first-hand complaint, with one important limit. A bot-detection vendor says that 58% of the arrivals it logged from about $900 of ChatGPT ads were bots. This is the vendor's own server log from one small test, not an audit of billed clicks. One other advertiser says "99% bots." Both are unverified (https://www.reddit.com/r/adops/comments/1x643rm/we_spend_900_to_check_bot_rate_on_open_ai_ads_58/).
- We cannot show idea 5 live in one day. Brand Guard reuses part of it: the tracked-link log marks clicks that look like bots.

### 2a. The pick: Brand Guard

**One user:** the person who runs paid social at a small DTC brand or a small agency. That person makes 8 to 20 new creatives a month, and each human UGC video costs about $200 to $500. These figures come from vendor blogs and are directional only (https://billo.app/blog/how-many-ad-creatives-do-you-need/, https://inbeat.agency/blog/performance-creative-pricing-guide).

**Akhil's real edge.** Use it only here:
- Sportacle is the first brand. It has rules that its own team broke before:
  - Say "cricket AND tennis," never cricket alone.
  - Say "89,000 players," never "visitors."
  - Use no em dashes.
  - Never use the line "No app, no install."
- Sportacle has a first-party visits and attribution ledger.
- It has a real paid baseline: X ads on Aug 12 to 14 2026 cost a small budget for several thousand clicks.
- These items make the demo real instead of a fake brand.

### 2b. Hour-by-hour plan

Treat 4 PM as the submit time. Note that the public page says the event ends at 6 PM and gives no deadline. Confirm the time at check-in.

1. **9:00–9:30.** Check in. Read the problem-statement email from the organizers. Ask staff three questions:
   - Must the build be on Base44 only?
   - What is the submit time and the demo length?
   - Can the Oasis team give a Pro trial or the credit code for Slack, iMessage or WhatsApp?
2. **9:30–10:00.** Send Base44 Prompt 1 (entities and layout). Check that the app loads with all screens.
3. **10:00–11:00.** Send Prompt 2. The brief makes 6 variants with InvokeLLM, a JSON schema and GenerateImage. Check that 6 different angles appear.
4. **11:00–12:00.** Send Prompt 3 (the Brand Guard check). Put one known rule break in the brief on purpose. Check that the tool catches it with a quote.
5. **12:00–12:30.** Eat. Do 2 customer interviews (section 2h).
6. **12:30–13:30.** Send Prompt 4: approval queue, audit log and tracked links. The links use a backend function at `/functions/go`. Check that one click writes a Click row.
7. **13:30–14:30.** Connect Oasis (section 2e). Check that the room shows the 4 agents and that one message gets an answer.
8. **14:30–15:15.** Load the real Sportacle brand kit. Run the full flow 3 times. Then stop all feature work.
9. **15:15–15:45.** Record the 90-second video. Post it on X for Best Content.
10. **15:45–16:00.** Submit. Do 1 more interview if time permits. Do not change the app after 15:15.

Credits:
- Builder gives 250 message credits. One prompt costs about 0.5 to 4 credits (https://docs.base44.com/Account-and-billing/Credits.md).
- Plan for 60 prompts or fewer. Use Plan mode. Ask for one feature per prompt (https://docs.base44.com/Getting-Started/Prompt-guide.md).

### 2c. Data model (Base44 entities)

- **Brand:** name, voice, rules (list), banned_phrases (list), must_say (list), colors, logo_url
- **Brief:** brand_id, product, audience, channel, goal, budget, status
- **Variant:** brief_id, angle, headline, body, image_url, diversity_tag
- **GuardCheck:** variant_id, score (0–100), pass (bool), violations (list of {rule, quote, fix}), model
- **Approval:** variant_id, approver, decision (approve/reject/edit), note, created_at
- **TrackedLink:** variant_id, slug, dest_url
- **Click:** link_id, created_at, user_agent, referrer, bot_guess (bool)

### 2d. Base44 prompts (send them in this order)

**Prompt 1:**
> Build "Brand Guard" for a paid-social lead at a small DTC brand. Who: one marketer who makes 10–20 ad creatives a month and gets blamed when an ad is off-brand. What: they paste a brief, the app makes ad variants, checks each one against the brand's written rules, and they approve or reject each one. Why: review and fixing of off-brand AI output eats the time AI saves. Create entities Brand, Brief, Variant, GuardCheck, Approval, TrackedLink, Click with these fields: [paste 2c]. Screens: Brand Kit, New Brief, Variants board, Approval queue, Audit log, Results. Style: dark background, one lime accent, large type, no gradients. Do not build features beyond these screens yet.

**Prompt 2:**
> On New Brief submit, call InvokeLLM (model gpt_5_4) with a response_json_schema that returns 6 variants. Each variant has angle, headline, body, image_prompt and diversity_tag. Each of the 6 must use a different angle (proof, pain, humor, demo, social proof, offer). Then call GenerateImage for each image_prompt and pass the brand logo_url as a reference image. Save each result as a Variant. Show the variants as cards on the Variants board with a loading state for each card.

**Prompt 3:**
> Add a "Brand Guard" step after each Variant is saved. Call InvokeLLM (model claude_sonnet_4_6) with file_urls=[image_url] and the Brand's rules, banned_phrases and must_say. Return JSON: score 0–100, pass boolean, violations as a list of {rule, quote, fix}. Save it as a GuardCheck. On each card, show a green or red badge, the score and each violation, with the exact quoted text. Add a "Fix it" button that rewrites only the text that breaks a rule and runs the check again. Do not change anything else.

**Prompt 4:**
> Add an Approval queue. A variant enters the queue only if its GuardCheck passes. Approve, Reject and Edit save an Approval row with approver, decision, note and time. The Audit log shows every GuardCheck and Approval in time order. On Approve, create a TrackedLink with a short slug. Make a backend function "go" that reads the slug, saves a Click (user_agent, referrer, time, bot_guess = true if the user agent looks like a bot or data-center client), then redirects to dest_url. The Results screen shows clicks per variant and the bot share.

**Prompt 5 (only if time permits):**
> Add a "Send to my team" button on a Brief. It calls a backend function that POSTs the brief and the brand rules to [Oasis endpoint from section 2e] and shows the returned link. Keep any keys in secrets inside the backend function.

### 2e. Oasis integration (plan 1 to 1.5 hours)

What we know from the Oasis docs:
- Oasis offers a remote MCP server at `https://mcp.joinoasis.com/mcp`. Its tools include create_agent, create_room, send_message and list_messages (https://joinoasis.com/docs/llms-full.txt).
- Oasis also offers a no-auth REST call, `POST https://api.joinoasis.com/api/v1/team-drafts`. The call creates a full team and returns a link that the user opens to claim it (https://joinoasis.com/agents.md).
- We found no public inbound webhook.
- Slack, iMessage and WhatsApp need Pro ($199/month, 14 days free) (https://joinoasis.com/pricing).

The plan:
1. From the Base44 backend, call team-drafts to make four agents: Strategist, Creative, Brand Guard and Analyst. Show the claim link in the app.
2. Before the demo, build one room. Put the agents and Akhil in it, and connect it to iMessage or Slack.
3. In the demo, send the brief in iMessage. Then show the same run in Base44.
4. At 9 AM, ask Naveen or Bria how an Oasis agent can call a Base44 function URL. If no way exists, say so on stage. Keep the Oasis room as the team's shared memory of the brand rules and approvals.

### 2f. 90-second demo script

- **0–10 s:** "AI makes ads fast. Fixing off-brand AI ads eats the time it saved. 100 agency leaders said this in 2026."
- **10–25 s:** Akhil texts a brief to his Oasis team in iMessage: "Holiday ad for Sportacle, Gen Z, Instagram."
- **25–45 s:** Six variants appear in Base44, each with a different angle.
- **45–60 s:** Brand Guard flags a red card. It quotes "cricket game" and says the rule is "say cricket AND tennis." Akhil clicks "Fix it" and the card turns green.
- **60–75 s:** Akhil approves the card. The audit log shows who approved what and when. A tracked link appears, and a judge scans it. The click appears live, with the bot check.
- **75–90 s:** "Our users are paid-social leads at small brands. They pay $200 to $500 for one UGC video. Brand Guard costs less per month. Next we connect Meta results."

### 2g. Pitch

- **Who pays:** the paid-social lead at a small DTC brand, and the small agencies that serve those brands.
- **How much:** this is a hypothesis to test, not data. Charge $199 to $499 a month. That sits between AdCreative.ai at $39 a month and Icon at $399 to $999 a month. It is far below Smartly at about $90K a year (https://www.g2.com/compare/adcreative-ai-vs-smartly, https://pricingsaas.com/companies/icon). Compare the price to one UGC video at $200 to $500.
- **Market:** US AI-powered ad spend is about $57B in 2026. This is eMarketer's figure, with a broad scope (https://www.emarketer.com/content/ai-powered-ad-spend-will-hit--57-billion-2026-brands-go-all-in). Do not claim a narrower market size; we did not find one.
- **Why now:** Agencies run many separate AI tools. 56% use 3 or more AI approaches, and only 8% have a coordinated approach (Innervate). Brand governance is the stated gap.

### 2h. Five customer questions for the venue

1. "Tell me about the last AI ad you rejected. What was wrong with it?"
2. "Who approves creative today, and how long does one approval round take?"
3. "Where do your brand rules live now: a PDF, Notion, or someone's head?"
4. "What do you pay now for creative tools or UGC, each month or each video?"
5. "What proof would make you trust an approved variant enough to spend on it?"

### 2i. Risks

- **Oasis link is unproven.** We found no webhook, and the Pro channels need a trial. Fix: ask at 9 AM. Use team-drafts plus a room that you build before the demo.
- **Credits.**
  - When integration credits run out, backend functions stop and users see only a general error (https://docs.base44.com/Account-and-billing/Credits.md).
  - The AI builder can break features that work. Fix: freeze at 15:15 and keep the prompts small.
- **Rules are unconfirmed.** The public page does not say "Base44 only," "4 PM" or "company, not project." Edits made with an outside coding agent through MCP may not count as "built on Base44." Build in the Base44 chat.
- **Proof of performance is thin on the day.** Only clicks come back. Say that plainly, and show the Sportacle ledger as the plan for real results.
- **Judge taste.** Aditya is skeptical of low-authenticity AI influencers (https://www.netinfluencer.com/sambhav-chadha-breaks-down-augmentum-media-playbook-for-health-wellness-brands/). Do not make fake AI faces.
- **Image quality.** GenerateImage returns about 1024 px PNG images. Check each image before the demo.

## 3. What the best products actually do

- **Olyzon (Track 1):**
  - Agents plan, activate and measure across CTV, YouTube, social, audio and DOOH.
  - They run on top of existing DSPs such as Amazon DSP, DV360 and The Trade Desk.
  - The buyer sets budget caps and approval limits, and an audit log records every step.
  - An email agent writes IOs, but the human sends them (https://www.martech360.com/news/media-growth/olyzon-launches-its-agentic-orchestration-platform-for-advertising).
- **AdCP (Track 1):** an open, early agent-to-agent ad standard that runs on MCP. Yahoo, PubMatic, Scope3 and others back it (https://github.com/adcontextprotocol/adcp).
- **Profound, Peec, Scrunch, AthenaHQ (Track 2):** these tools track brand mentions in AI answers. They cost from about $95 a month up to enterprise quotes.
- **ChatGPT ads (Track 2):** self-serve since May 5 2026, with CPC bidding (https://openai.com/index/new-ways-to-buy-chatgpt-ads). Advertisers complain about weak measurement.
- **ChatGPT Instant Checkout (Track 2):** OpenAI pulled it back in 2026 (https://www.modernretail.co/technology/what-went-wrong-with-chatgpts-instant-checkout/).
- **Publisher money from AI (Track 3):**
  - TollBit is a marketplace that charges AI firms per use and blocks bots.
  - Cloudflare pay-per-crawl is in closed beta.
  - Perplexity Comet Plus gives 80% of a $5 plan to publishers (https://www.axios.com/2025/08/26/perplexity-comet-plus-subscription).
  - ProRata/Gist reportedly splits ad revenue 50/50 (one source only).
- **Creative tools (Track 4):**
  - Pencil starts at about $14 a month and does not run campaigns.
  - AdCreative.ai starts at $39 a month.
  - Marpipe starts at about $199 a month and Motion at about $250 a month.
  - Icon costs $399 to $999 a month.
  - Smartly is sold by sales staff, at about $90K a year.
  - None of the sources we read shows a strong mix of brand guardrails and proof that the ads perform. That gap is Brand Guard's place.

## 4. Where the evidence disagrees, and what we do not know

Where the sources disagree:
- **Volume and variety.** Vendors push 8 to 20 creatives a month and AI UGC at $5 to $20. Meta and Search Engine Land say variety matters more than volume.
- **Where trust is highest.** Digiday says marketers trust AI most for buying. Innervate says agencies still struggle with brand safety in creative. Both point to guardrails.
- **Hours lost.** "11 hours per campaign" and "12 hours per week" use different bases. Neither number is verified.
- **ChatGPT-ad bots.** One self-interested vendor and one other advertiser report bots. OpenAI has not answered. The 58% figure is a share of the vendor's own logged arrivals, not of billed clicks.
- **Rules.** The task brief says "built on Base44, submit 4 PM." The public page says neither.
- **Prices.** Tool prices differ between sources. For example, AthenaHQ is listed at $95 and at $295.

What we do not know:
- The judging criteria and weights, and how "Best Content" is scored.
- Any public post from any judge.
- Past winners of localhost:nyc, Plug and Play or Base44 hackathons.
- Direct X and LinkedIn posts from buyers. Reddit voice was limited to a few threads.
- Any publisher's stated willingness to pay.
- How an Oasis agent calls an outside app, and the real Oasis free-tier limit.
- Base44 rate limits and the full list of models with their credit costs.

## 5. Cheap experiments to run with our own data

1. **Rule-catch test (before 10 AM, 15 minutes).**
   - Write 10 Sportacle ad lines. Put a known rule break in 5 of them, for example "cricket game," "visitors," an em dash, or "no app, no install."
   - Run the Brand Guard prompt on all 10.
   - Pass if it catches 5 of 5 breaks and wrongly flags 1 clean line or fewer. Put this hit rate on the demo slide.
2. **Paid-click truth check (tonight, 30 minutes).**
   - Compare the several thousand X clicks billed on Aug 12 to 14 with arrivals that the Sportacle ledger logged for the same UTM tags.
   - If the gap is large, it is a real, first-party "billed clicks are not visits" proof point for the tracked-link feature.
3. **Live tracked-link test (13:30, 10 minutes).**
   - Approve one variant. Open its link from a phone, from a laptop and with `curl`.
   - Check that 3 Click rows appear and that `curl` gets `bot_guess = true`.
4. **Five venue interviews.**
   - Ask the questions in section 2h. Write down the exact price each person says they pay now.
   - If 3 of 5 name off-brand rework as a real cost, keep the Brand Guard pitch.
   - If 3 of 5 publishers talk about bot traffic instead, change the pitch toward idea 2. The robots.txt scan takes about 1 hour to build on Base44.
5. **Diversity check.**
   - Generate 6 variants twice from the same brief.
   - If more than 2 angles repeat, tighten the angle list in Prompt 2. Variety is the claim, not volume.