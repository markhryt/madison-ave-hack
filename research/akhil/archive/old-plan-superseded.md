# Brand Guard Arena: plan for the Madison Avenue hackathon

**Event:** Madison Avenue: The Media and Advertising Hackathon (localhost:nyc + Plug and Play + Base44)
**When and where:** Friday, Dec 11 2026, Project Farmhouse, 76 E 13th St, NYC. Arrive 8:45 to 9:30 AM, because the room fills up.
**Deadline:** Submit by 4:00 PM. Be back in the room by 4:15 PM for judging. Confirm both times at check-in, because one page says the event ends at 6 PM.
**Rule:** Build the project on Base44.
**Prizes:** Overall $1,000. Best use of Oasis $500 + $1,000 credit. Best Content $150.

---

## 1. The idea in one line

**An AI ad team for small brands. Before any ad runs, it checks the ad against the brand's rules, tests it on a 3D stadium of 1,000 AI audience members, and waits for a human YES in the team chat. Then real clicks prove which ad works.**

---

## 2. What the organizers asked for

The event lists 4 tracks:
1. **Agents Buy Media:** AI agents that plan, negotiate and buy media from one brief.
2. **Ads After Search:** help brands show up inside ChatGPT, AI answers and shopping agents.
3. **Save the Publisher:** new revenue for publishers when AI takes their traffic.
4. **The Creative Department:** "AI creative with taste, brand guardrails and proof that it performs."

We build for **track 4**. Our product matches its sentence almost word for word:
- taste = the AI audience score;
- brand guardrails = the rule check;
- proof = real clicks.

Our hook (ChatGPT Ads rewrites ads) also connects to **track 2**.

The organizers also said: "build a company, not a project." That means one specific user, real customer talks, who pays and how much.

---

## 3. The problem (with evidence)

### 3a. From the view of a small startup's marketer
1. **Getting found is the top pain.** AI made building fast, but nobody finds the product. Founders on Hacker News and X say "distribution is the hardest part."
2. **AI now makes the ads, and AI slop hurts brands.** An ad agency founder on X: "run the wrong AI slop and you're going to hurt your brand" ([link](https://x.com/daniellgoldstei/status/2131179123376881974)). Another founder: "brand guidelines are written for humans. AI can't read them" ([link](https://x.com/sohmehta/status/2072893844019187936)).
3. **Small brands cannot test before they spend.** Managed creative testing starts near $5,000 a month ([link](https://www.growthmentor.com/blog/creative-testing-with-small-ads-budget)).
4. **Clicks are not customers.** In one B2B test on ChatGPT Ads, 336 paid clicks came from 146 organizations, and only 5 matched the ideal customer ([link](https://www.searchenginejournal.com/6-months-into-chatgpt-ads-advertisers-still-dont-know-what-good-looks-like/582123/)).

### 3b. From the view of the ad platforms (Meta, Google, Reddit, ChatGPT)
1. **Platforms now change ads with no human approval.**
   - Since Oct 30 2026, ChatGPT Ads has "creative enhancements" on by default. They can rewrite headlines, change images and change the destination URL, and advertisers cannot preview each variant ([OpenAI help](https://help.openai.com/en/articles/20001614), [SEJ](https://www.searchenginejournal.com/chatgpt-ads-turns-on-automatic-ad-changes-by-default/)).
   - Meta's AI ad tools changed real products in ads. A pajama dress became a shirt and trousers. REI was "auto-enrolled" into an "inaccurate" image ([link](https://thenextweb.com/news/meta-ai-ad-tools-brands-chaos)).
   - Google moves campaigns into AI Max automatically from September 2026.
2. **Advertisers do not trust what they cannot see.** Liquid Death's chief media officer says the lack of transparency outweighs the efficiency gains ([link](https://www.emarketer.com/content/meta-faces-backlash-automated-ad-system-drains-budgets-with-little-payoff)).
3. **The ranking systems want many different ads.** Meta's Andromeda system rewards distinct concepts, not near-copies ([Dentsu](https://www.dentsu.com/ae/en/our-latest-thinking/meta-andromeda-strategy)). Small brands cannot make many safe, different ads.
4. **New channels have bot clicks and no benchmarks.** One vendor study found invalid clicks of up to 34% for some ChatGPT advertisers, and 3.6x more hosting/proxy clicks than on Google ([link](https://ppc.land/trafficguard-finds-up-to-34-of-clicks-on-some-chatgpt-ads-were-invalid/)). Note: the vendor sells click checks.
5. **What changes next (2027):** agents will buy the media themselves (the AdCP protocol, Olyzon), and ads will live inside AI answers. Every one of these steps needs a rule check and a human YES before money moves.

### 3c. The gap
No product we found sells small brands one cheap tool that does all 3:
- a **pre-spend check** (brand rules + audience test);
- a **human approval gate**;
- **proof of results**.

---

## 4. The market: who does what today

| Product | What it does | Price / money | What it does NOT do |
|---|---|---|---|
| Okara | "AI CMO": SEO, GEO tracking, Reddit/HN replies | $99/mo | No brand-rule gate, no audience test |
| Render AI (YC W27) | AI CMO that makes and runs ads across channels | Reported $2M ARR (one source) | Runs ads; no human YES before each ad |
| Creatify | Product URL to video ads | $9M ARR, $15.5M Series A | Generates; no guard |
| Arcads | AI UGC actors | From about $110/mo, Trustpilot about 2.5/5 | Generates; quality complaints |
| Profound, Peec | Track the brand in AI answers | Profound raised about $335M | Tracks; does not fix ads |
| Artificial Societies (YC W25) | Simulates your LinkedIn audience to test posts | n/a | Posts, not ads; no brand rules, no YES, no real clicks |
| Olyzon (a judge's company) | Agents buy media across CTV/social/audio/DOOH, with approval limits | Enterprise | Enterprise media buying, not small-brand creative |

**Our place:** we do not compete on making ads (crowded). We sell **trust and proof**: the check, the audience test, the human YES and the real clicks.

---

## 5. The product: what the user sees

**User:** the founder or the single marketer of a small brand (1 to 20 people). That person uses AI to make ads and has no brand team.

**First real customer:** our own game, **Sportacle** (webcam cricket and tennis in the browser, 89,000 players). Its brand rules are real, and the team broke them before:
- Always say "cricket AND tennis," never cricket alone.
- Say "89,000 players," never "visitors."
- No em dashes.
- Never use the line "No app, no install."

### The 5 steps
1. **Brief.** The user types one line: "Holiday ad for Sportacle, Gen Z, Instagram." The app makes 6 ad variants, each with a different angle (challenge, humor, proof, demo, social proof, offer).
2. **Brand Guard.** Each variant gets a green or red badge. A red badge shows the exact words that break a rule, the rule, and a fix. Example: *"cricket game" breaks "say cricket AND tennis."* The user clicks **Fix**, and the variant turns green.
3. **The 3D Arena.** A night stadium with 1,000 AI audience members. The ad plays on the big screen. The seats glow green, grey or red as the ratings arrive, and short quotes float up. The app shows a score, the reasons, and "Keep / Change" actions.
4. **Human YES in Oasis.** The variants that pass go to an Oasis room, where the team and the agents work together. A human replies YES. Base44 records who approved which variant, and when.
5. **Proof.** Each approved variant gets a tracked link and a QR code. Each real click lights up a seat live, with a bot flag. The screen shows the swarm's prediction next to the real result.

---

## 6. The 1,000-agent swarm (who sits in the stadium)

### Who already does this, so we can copy the concept
- **Artificial Societies** (YC W25) simulates your LinkedIn audience so you can test posts ([YC post](https://x.com/ycombinator/status/1896576297003807005)). It says it uses "three million AI people" ([post](https://x.com/pukerrainbrow/status/2097929069992235490)).
- **MiroFish** is an open-source swarm engine. A viral article (534K views) says it simulates 1,000,000 AI agents ([post](https://x.com/Mr_Buzzoni/status/2033464748503683275)). It runs on **OASIS by CAMEL-AI** ([GitHub](https://github.com/camel-ai/oasis)), which supports up to 1M social-media agents.
- **Corey Ganim** promotes "AI agent focus groups" with 13 personas ([post](https://x.com/coreyganim/status/2060107343950745917)).
- **Eric Seufert, Dec 6 2026:** "Creative pre-testing may be the most popular use case for AI-enabled tools among marketing teams right now." His open question is how much real data you need to calibrate a synthetic audience ([post](https://x.com/eric_seufert/status/2129611318994866573)). **Our answer:** the real clicks in the room calibrate the swarm live.

### The seats: 1,000 AI people
- Each person is a mix of traits: age, country, main app (Instagram, TikTok, X, ChatGPT), interests, scroll style (fast or slow), skepticism and budget.
- **Each stadium section is one audience group,** for example Gen Z gamers, cricket fans, tennis players, parents, skeptics, India and US. If a whole section turns red, the user sees at once which group the ad loses.

### The 4 tasks of each seat (for each ad)
1. **Stop:** Would I stop scrolling in the first 2 seconds?
2. **Get it:** Do I understand what this is?
3. **Trust:** Does it feel real, or like AI slop or a scam?
4. **Act:** Would I click or play? Give one short quote.

### The 6 field judges (they stand on the pitch, one job each)
1. **Brand Guard:** checks the brand rules and quotes each break.
2. **Meta Policy:** checks platform ad rules.
3. **ChatGPT Rewrite Check:** if ChatGPT rewrites this headline, is it still on-brand?
4. **Hook Coach:** reviews the first line.
5. **Claims Check:** flags false or risky claims.
6. **Bot Watch:** checks the real clicks for bots.

**Total: 1,006 agents.**

### How to run 1,000 agents fast and cheap
- Do **not** make 1,000 separate model calls.
- Make **about 20 calls at the same time**. Each call rates 50 seats and returns one JSON list.
- This takes about 20 to 40 seconds and costs a few dollars with a small model.
- Make the calls from a **Base44 backend function with our own API key in Base44 secrets**, so that Base44 integration credits do not run out.

### Honest limit
Vendor numbers say synthetic personas match real people only about 48% to 88% of the time ([link](https://listenlabs.com/articles/best-ai-persona-simulators-ad-testing/)). On X, critics call MiroFish "a chatbot in a fancy suit." So the line on stage is: **"The crowd screens the ads first, and real clicks confirm."** Never say "it predicts the future."

---

## 7. The 3D stadium (how to build it)

- Base44 builds 3D with **three.js** ([Base44 3D page](https://base44.com/ai-game-maker/3d-game)). We can add npm packages through the Base44 chat ([docs](https://docs.base44.com/Building-your-app/NPM-packages)).
- **Risk:** one Base44 feedback post says its three.js setup "is not able to read" GLB model files ([link](https://feedback.base44.com/p/3d-loaders-for-threejs), undated). So **build the stadium from code shapes**:
  - a bowl stadium (a lathe shape), with tiered rings of seats;
  - 1,000 people as **instanced** low-poly figures (capsule body + sphere head), with one draw call for all;
  - 4 floodlight towers, a big screen that shows the ad image as a texture, a green pitch, fog and a dark sky;
  - each seat's colour comes from its rating: green = would act, grey = neutral, red = no;
  - quotes float up from 5 to 10 random seats;
  - a real click makes one seat flash gold.
- At 9:30 AM, test GLB loading for 10 minutes. If it works, use our stadium and crowd models from Sportacle. If not, keep the code shapes.
- **Fallback:** if Base44 cannot render the scene at all, host only the stadium view as a static page and embed it. Tell the judges. All data, logic and functions stay in Base44.

---

## 8. Oasis (for the $500 prize)

- **What Oasis is:** "Where humans and agents come to work." A **Room** is a group chat for humans and AI agents, with shared memory and permissions ([joinoasis.com](https://joinoasis.com)).
- **What the founders value** ([manifesto](https://joinoasis.com/manifesto)): "coordination," not "automation." The human stays "in control." "AI shouldn't be single-player."
- **What we use:**
  - REST API: `https://api.joinoasis.com/api/v1`, header `X-API-Key`. Endpoints include `GET|POST /rooms/{room_id}/messages` and `GET /organizations/{org_id}/pending-approvals`. These come from a summary of the docs, so check the exact fields at 9:30.
  - Tool mode **"Ask first"** posts an approval card before an agent acts.
  - No webhook is documented, so Base44 must **poll** for the approval.
- **Our Oasis loop:**
  1. A Base44 function posts the passed variant (image, text, score) into the room and mentions the Oasis teammate.
  2. The teammate's publish action is set to "Ask first," so a card appears.
  3. A human approves in the room.
  4. Base44 polls for the approval and flips the variant to Approved.
- **Fallback:** if the card does not work, post the variant as a room message, the human replies "YES," and Base44 reads the reply. Tell the judges.
- **Plans:** the Free plan has 50 teammates and 1,000 messages. Slack, WhatsApp and iMessage need Pro ($199/mo, 14 days free). Ask the Oasis team at the event for a trial or the credit code.
- **Why it wins:** the human YES is real work inside their room, which is exactly their message. The Oasis templates we saw include no ad template.

---

## 9. Base44 (the backbone)

Base44 sponsored the prizes at the Latinos x AI hackathon in NYC (Oct 10 2026) and published this rubric ([Devpost](https://latinos-x-ai-hackathon-nyc.devpost.com/)):
- **Track impact:** "built by someone who knows it from the inside."
- **Functionality:** "Click the live demo link. A rough demo that runs beats a polished concept that doesn't."
- **Base44 integration:** "Base44 is the backbone of a working product."
- **Presentation:** "you understood it completely in 3 minutes."

This event may use other criteria, but we build to this one. The winners there used Base44 for the database, the forms, the review queue, the dashboard and the backend functions, with real data.

### Data model (Base44 entities)
- **Brand:** name, voice, rules (list), banned_phrases (list), must_say (list), colors, logo_url
- **Brief:** brand_id, product, audience, channel, goal, status
- **Variant:** brief_id, angle, headline, body, image_url, status (draft / guarded / approved / rejected)
- **GuardCheck:** variant_id, pass (bool), score, violations (list of {rule, quote, fix})
- **Persona:** section, age, country, app, interests, scroll_style, skepticism (1,000 rows, made once)
- **Rating:** variant_id, persona_id, stop, get_it, trust, act (0 to 1 each), quote
- **ArenaResult:** variant_id, overall_score, predicted_click_rate, by_section (JSON), keep (list), change (list)
- **Approval:** variant_id, approver, decision, note, created_at, source (oasis / fallback)
- **TrackedLink:** variant_id, slug, dest_url
- **Click:** link_id, created_at, user_agent, referrer, bot_guess

### Backend functions
- `generateVariants`: brief to 6 variants (LLM with a JSON schema, plus GenerateImage).
- `guardCheck`: variant + brand rules to pass/fail, quotes and fixes.
- `fixVariant`: rewrites only the text that breaks a rule, then runs the check again.
- `runArena`: 20 parallel LLM calls x 50 personas each, which saves Ratings and an ArenaResult.
- `sendToOasis` / `pollOasis`: post to the room, then read the approval.
- `go`: the tracked link redirect. It saves a Click with a bot guess, then redirects.

### Base44 prompts (send them in this order, one feature each)
1. *"Build 'Brand Guard Arena' for the one marketer at a small brand who makes AI ads and gets blamed when an ad is off-brand. Create entities [paste the data model]. Screens: Brand Kit, New Brief, Variants board, Arena, Approvals, Results. Dark background, one lime accent, large type, no gradients. Build only these screens now."*
2. *"On New Brief submit, call the LLM with a JSON schema that returns 6 variants (angle, headline, body, image_prompt). Each must use a different angle: challenge, humor, proof, demo, social proof, offer. Call GenerateImage for each image_prompt. Save each as a Variant and show them as cards with a loading state."*
3. *"After each Variant is saved, run a Brand Guard check: send the text and image with the Brand's rules, banned_phrases and must_say. Return pass, score and violations as {rule, quote, fix}. Save a GuardCheck. Show a green or red badge and each quote on the card. Add a 'Fix it' button that rewrites only the breaking text and runs the check again."*
4. *"Add the Arena screen: a full-screen three.js stadium built from code shapes (no model files). It has a bowl with tiered seats, 1,000 instanced people, 4 floodlights, a big screen showing the variant image, a green pitch, fog and a night sky. Color each person from their Rating: green, grey or red. Float short quotes above 8 random seats. Group the seats into 6 labeled sections."*
5. *"Add the backend function runArena: load 1,000 Personas, split them into 20 groups of 50, and call the LLM for all 20 groups in parallel with our API key from secrets. Each call returns stop, get_it, trust, act and a quote for each persona. Save the Ratings and an ArenaResult with the score by section, the predicted click rate, and keep/change lists."*
6. *"Add Approvals: when a variant passes the guard, call sendToOasis, which POSTs the variant to our Oasis room. Poll for the approval every 5 seconds. On YES, save an Approval and create a TrackedLink with a QR code."*
7. *"Add the backend function 'go': read the slug, save a Click (user_agent, referrer, time, bot_guess = true if the user agent looks like a bot or a data-center client), then redirect to dest_url. On the Arena, flash one seat gold for each new Click, and show 'Predicted X% / Real room Y%'."*

Plan for 60 prompts or fewer, because the Builder plan has limited credits. Use one feature per prompt.

---

## 10. Build plan by the hour (2 people)

| Time | Akhil | Mark | Check |
|---|---|---|---|
| 8:45–9:30 | Check in. Ask: the deadline, the Best Content rule, an Oasis key or trial. | Get Base44 and Oasis accounts ready. Write the Sportacle brand rules. | Written answers |
| 9:30–10:00 | Test one three.js scene in Base44 and a 10-minute GLB test. | Test one Oasis room message from a Base44 function. | A cube renders, and a message shows in the room |
| 10:00–11:30 | Prompts 1 to 3: entities, variants, guard + Fix. | Make 1,000 Personas (a script or LLM, saved once). Talk to 2 people in the room. | One red variant turns green |
| 11:30–13:00 | Prompt 4: the 3D Arena. | Prompt 5: runArena with 20 parallel calls. | Seats colour from real ratings |
| 13:00–14:15 | Polish the Arena: quotes, sections, score panel. | Prompt 6: the Oasis approval loop + fallback. | One real YES flips the status |
| 14:15–15:00 | Prompt 7: QR, `go` links, gold seats, predicted vs real. | Talk to 3 more people. Get one quote on price. | A phone click lights a seat |
| 15:00–15:15 | Run the full flow 3 times together. | Same. | Works 3 times in a row |
| 15:15–16:00 | **Freeze the code.** Record the 60 to 90 s video. | Post the video on LinkedIn and X (tag the pages they list). Submit on Devpost. | Submitted before 4:00 |

---

## 11. The 3-minute demo script

1. **(0:00–0:20) Hook:** "AI makes your ads now. Since Oct 30, ChatGPT Ads rewrites headlines by default, and you can't preview each version. Meta's AI turned a dress into pants in a live ad. Small brands have nobody to say no."
2. **(0:20–0:40) Brief:** Type "Holiday ad for Sportacle, Gen Z, Instagram." Six ads appear.
3. **(0:40–1:10) Guard:** Two ads are red. Read one: "'cricket game' breaks the rule 'say cricket AND tennis'." Click Fix, and it turns green.
4. **(1:10–1:50) Arena:** Open the stadium. 1,000 AI people rate the ad, and the seats turn green and red section by section. "Gen Z loves the challenge hook. Parents don't get it. Keep the hook, cut line two. Predicted click rate: 34%."
5. **(1:50–2:20) Oasis YES:** The ad goes to our Oasis room. A teammate replies YES. The status flips to Approved. "Nothing runs without a human YES."
6. **(2:20–2:45) Proof:** "Scan this now." The judges scan the QR code. Their seats light up gold. "Predicted 34%. Real room: [X]%."
7. **(2:45–3:00) Business:** "Small brands, $99 a month. Testing agencies charge $5,000 a month. We use it on our own game, which has 89,000 players. Next: the same YES gate for creator and clipper content."

---

## 12. The pitch (who pays and how much)

- **User:** the founder or the single marketer at a small brand or startup.
- **Second payer:** small agencies that run ads for many brands.
- **Price (a hypothesis to test in the room):** $99 a month per brand. Anchors: Okara AI CMO costs $99 a month, Arcads starts near $110 a month, and managed creative testing starts near $5,000 a month.
- **Why now:** platforms automate ads by default (ChatGPT, Meta, Google), and agents will soon buy media. Every step needs a check and a human YES.
- **Moat over time:** each brand's real clicks calibrate its own AI audience. The more you use it, the more accurate your crowd gets.

---

## 13. Why this wins each prize

**Overall ($1,000):**
- It answers the exact track sentence: taste, guardrails and proof.
- It follows the Base44 rubric: a real problem from inside, a live demo the judges use themselves, Base44 as the backbone, and a clear 3-minute story.
- All 3 winners at the last NYC ad hackathon (AdWeek NYC, Oct 2025) scored ads with reasons before spend ([Devpost](https://gen-ai-advertising-nyc.devpost.com/)). Our Arena does this in a way people can see.
- It follows our own winning formula from the Gemini NYC hackathon (1st place + Best Use of Managed Agents): a live 3D stadium, a visible multi-agent loop, a gate that refuses bad output, and proof that it works.

**Best use of Oasis ($500):**
- The human YES happens inside an Oasis room. That is the founders' "coordination, human in control" message.
- Oasis has no ad template among the ones we saw, so we fill a gap in their catalog.

**Best Content ($150):**
- At localhost:nyc's last hackathon (Creator Economy Hack, Nov 22 2026), this prize went to the best **LinkedIn post** about the build, with the listed pages tagged ([Devpost](https://creator-economy-you-hack.devpost.com/)).
- A 60-second video of 1,000 seats turning red and green, then lighting gold from real phones, is easy to share.

**Judge fit (from their bios):** 6 judges work in content, creators or brands: the UGC strategist, the influencer agency, the creatine brand, the Oasis creator, the events CMO and the app founder. The Olyzon judge's company sells the same principle for media buying: "the agent does the orchestration, the human keeps the decision."

---

## 14. Questions to ask people in the room (talk to 5)

1. "Tell me about the last AI ad you rejected. What was wrong with it?"
2. "Who approves your ads today, and how long does one round take?"
3. "Where do your brand rules live now: a PDF, Notion, or someone's head?"
4. "What do you pay now for creative tools, testing or UGC?"
5. "Would you pay $99 a month for this? Why or why not?"

Write down the exact words and prices. Put the count in the pitch, for example: "4 of 5 said yes."

---

## 15. Risks and what to do

| Risk | What to do |
|---|---|
| Base44 cannot load GLB models | Build from code shapes (the plan already does this). |
| Base44 cannot render the 3D at all | Host only the stadium view as a static page and embed it. Say so. |
| Base44 credits run out | Call the model from a backend function with our own key. Freeze at 3:15. |
| The Oasis approval card fails | Use a room message + a YES reply, and tell the judges. |
| The 1,000-rating call is slow | Use 20 parallel calls. Cache one finished run as a backup. |
| The demo breaks on stage | Record a full screen video at 3:15 as a fallback. |
| A judge asks "is the crowd accurate?" | "It screens; real clicks confirm. Each brand's real clicks calibrate its own crowd." |
| Fake AI faces | Do not use them. The influencer-agency judge does not like them. Use ad images and text only. |

### Do not say on stage
- Absurd's funding. The sources disagree ($5.3M or $500K).
- That Creia is run by AI agents. Only the event bio says so.
- That we matched the X ad clicks to visits. Those ads had no UTM tags.
- "It predicts the future."

---

## 16. Numbers we can say safely

- Sportacle: webcam cricket AND tennis in the browser, **89,000 players**, grown organically.
- ChatGPT Ads: creative enhancements on by default since Oct 30 2026 ([OpenAI help](https://help.openai.com/en/articles/20001614)).
- ChatGPT Ads B2B test: 336 clicks, 146 organizations, 5 matched the ideal customer ([SEJ](https://www.searchenginejournal.com/6-months-into-chatgpt-ads-advertisers-still-dont-know-what-good-looks-like/582123/)).
- Managed creative testing: about $5,000 a month ([GrowthMentor](https://www.growthmentor.com/blog/creative-testing-with-small-ads-budget)).
- Eric Seufert: creative pre-testing "may be the most popular use case for AI-enabled tools among marketing teams right now" ([X](https://x.com/eric_seufert/status/2129611318994866573)).

---

## 17. Where the full research is

- `research/small-startup-cmo-growth-2026-12-11/FINAL-PICK.md`: the final pick and the swarm design.
- `research/small-startup-cmo-growth-2026-12-11/REPORT.md`: the pains of small-startup marketers, the competitors and the pitch.
- `research/madison-ave-hackathon-2026-12-10/REPORT.md`: the tracks, the judges, Base44 and Oasis.
- `research/madison-ave-hackathon-2026-12-10/X-DEVPOST-OASIS-FINDINGS.md`: the X posts, the Devpost winners and the Oasis docs.
- `Brain-Check-Plan.md` (on the Desktop): the optional brain-model add-on (Meta TRIBE v2), Mark's steps for today with a 12:00 hard stop, and the company idea after the event.
