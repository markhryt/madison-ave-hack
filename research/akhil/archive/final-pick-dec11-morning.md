# FINAL PICK for Madison Avenue (Dec 11 2026): "Brand Guard Arena"

This file combines 3 research rounds:
- `../madison-ave-hackathon-2026-12-10/REPORT.md` (tracks, judges, Base44, Oasis)
- `../madison-ave-hackathon-2026-12-10/X-DEVPOST-OASIS-FINDINGS.md` (X, Devpost winners, the Base44 rubric)
- `REPORT.md` (small-startup CMO pains, funded startups, gaps) plus the ad-platform agent (summary in section 6)

## 1. What it is, in one sentence
An AI ad team for small brands. It cannot run an ad that breaks your brand rules. It tests each ad on a 3D stadium of AI audience members before you spend. Nothing runs until a human says YES in the team chat (Oasis). It then shows the real clicks.

## 2. The problem (with evidence)
1. **Distribution is the top pain for small startups.** Building is now easy, but nobody finds the product (HN, X; REPORT.md table, rank 1).
2. **AI now makes and changes ads without a human.**
   - ChatGPT Ads turned on "creative enhancements" by default on Oct 30 2026. They can rewrite headlines, change images and change the destination URL, with no preview of each variant (https://help.openai.com/en/articles/20001614 , https://www.searchenginejournal.com/chatgpt-ads-turns-on-automatic-ad-changes-by-default/).
   - Meta's AI tools changed products in ads. A pajama dress became a shirt and trousers, and REI was "auto-enrolled" into an "inaccurate" image (https://thenextweb.com/news/meta-ai-ad-tools-brands-chaos).
3. **Small brands cannot test before they spend.**
   - Managed creative testing starts near $5,000 a month (https://www.growthmentor.com/blog/creative-testing-with-small-ads-budget).
   - ChatGPT Ads has no benchmarks (https://www.searchenginejournal.com/6-months-into-chatgpt-ads-advertisers-still-dont-know-what-good-looks-like/582123/).
4. **Clicks are not customers.**
   - In one B2B ChatGPT-ads test, 336 clicks came from 146 organizations, and only 5 matched the ideal customer (same SEJ source).
   - A vendor study found invalid clicks of up to 34% by advertiser, and 3.6x more hosting/proxy clicks than on Google (https://ppc.land/trafficguard-finds-up-to-34-of-clicks-on-some-chatgpt-ads-were-invalid/).
   - Sportacle: a small budget bought several thousand X clicks, but very few came back the next day. Do not claim a click-to-visit match, because those ads had no UTM tags.
5. **The gap.** No product we found sells a cheap pre-spend check plus a human approval gate plus proof of results for small brands. The adjacent products:
   - Okara ($99/mo) and Render AI (YC W27) make and run marketing.
   - Creatify and Arcads make ads.
   - Profound and Peec track AI search.

## 3. The demo (3 minutes)
1. **Hook (15 s):** "Since Oct 30, ChatGPT rewrites your ads by default, and you can't preview each version. Meta's AI turned a dress into pants. Who says no?"
2. **Brief (15 s):** Paste "Holiday ad for Sportacle, Gen Z, Instagram" and the brand rules.
3. **Variants and guard (30 s):** 6 variants appear. Two are red, each with the quoted break: *"cricket game" breaks the rule "say cricket AND tennis."* Click **Fix**, and the variant turns green.
4. **The 3D Arena (40 s), the wow moment:**
   - A night stadium fills with about 60 AI audience members, built from 4 to 5 personas (Gen Z gamer, cricket dad, tennis student, skeptic, and others).
   - The ad plays on the big screen. Each seat glows green, grey or red as the reactions stream in, and short quotes float up ("I'd play this at lunch").
   - The score and the reasons appear: "Keep the challenge hook. Cut the second line."
5. **Oasis YES (30 s):** The approval card goes to the Oasis room with the team and the agents. A human replies YES, and Base44 flips the variant to Approved.
6. **Proof (30 s):** A QR code appears on the stadium screen. Judges scan it, and each real click lights up a seat in the Arena live, with a bot flag.
7. **Business (20 s):** "Small brands. $99 a month per brand (hypothesis). Testing agencies charge $5,000 a month. Next: the same YES gate for creator and clipper content."

## 4. Why it wins each prize
- **Overall:**
  - It matches the Creative Department track text almost word for word: "taste, brand guardrails, proof it performs."
  - Its hook fits "Ads After Search": ChatGPT Ads rewrites ads.
  - It matches the Base44 rubric: a real problem from the inside (your own game and brand rules), a live demo that judges use themselves (the QR click), Base44 as the backbone, and a story told in 3 minutes.
  - The AdWeek NYC 2025 winners all scored creative with reasons before spend. The Arena does this visibly.
- **Your own winning formula (Gemini NYC, $12.5K):** a live 3D stadium, a visible multi-agent loop, a gate that refuses bad output, and proof that it works. This is the same structure, in ads.
- **Oasis:** the founders want "coordination, not automation" and "human in control." The approval is real work done in the room, and Oasis has no ad template among the ones we saw.
- **Best Content:** the 3D stadium that lights up from real phone clicks makes a strong 60 to 90 s LinkedIn and X video.

## 5. How to build it (the 3D part, with honest risk)
- Base44 builds 3D with three.js (https://base44.com/ai-game-maker/3d-game), and you can add npm packages through the chat (https://docs.base44.com/Building-your-app/NPM-packages).
- **Risk:** one feedback post says Base44's three.js "is not able to read" GLB files (https://feedback.base44.com/p/3d-loaders-for-threejs, undated). So build the Arena **from code shapes**:
  - Instanced low-poly people (capsule body + sphere head) in tiered seats.
  - A bowl stadium (a lathe shape), floodlights, a big screen showing the ad image as a texture, and seat colours driven by the reaction data.
  - This is fast to render and looks good with lighting, fog and bloom.
- At 9:30, test GLB loading for 10 minutes. If it works, use your stadium or crowd models. If not, keep the code shapes.
- **Fallback:** if Base44 cannot render the scene, host only the Arena view as a static page and embed it, and say so. All data, functions and logic stay in Base44.
- The persona reactions come from one InvokeLLM call: 5 personas, a JSON schema with score, quote and reason, about 12 seats per persona.
- The rest of the build is as in `REPORT.md` section "Build plan", with the Arena work in the 12:30 to 13:15 slot.

### Order of build (stop features at 3:15)
1. 9:00–9:30: Ask the organizers 3 questions: the deadline (4 PM or 6 PM), the Best Content rule, and the Oasis key.
2. 9:30–10:00: Test the Oasis message post and one three.js scene in Base44.
3. 10:00–11:30: Entities, brief, variants and the guard with quotes and Fix.
4. 11:30–13:00: **The 3D Arena** and the persona scores.
5. 13:00–14:15: The Oasis approval loop. Fallback: a room message plus a Base44 button, and tell the judges.
6. 14:15–15:00: The tracked `/go` links, the live clicks lighting up seats, and the bot flag.
7. 15:00–15:15: Run the whole flow 3 times.
8. 15:15–16:00: Freeze. Record the video, post it on LinkedIn and X, and submit.

## 6. Ad-platform insider view (why this matters to Meta, Google, Reddit, X and ChatGPT ads teams)
- The ranking systems want many **different** creatives. Meta Andromeda rewards distinct concepts, not near-copies (https://www.dentsu.com/ae/en/our-latest-thinking/meta-andromeda-strategy). Small brands cannot supply them safely.
- Platforms push automation (ChatGPT rewrites, Meta AI creative, Google AI Max auto-upgrades from Sep 2026), but advertisers do not trust what they cannot see. Liquid Death's chief media officer says the lack of transparency outweighs the efficiency gains (https://www.emarketer.com/content/meta-faces-backlash-automated-ad-system-drains-budgets-with-little-payoff).
- New channels have thin measurement and bot clicks. ChatGPT Ads has no Auction Insights and no benchmarks.
- Reddit now auto-opts advertisers into ads between comments, under brand-safety settings (https://www.mediapost.com/publications/article/404641/reddit-expands-conversation-ads.html).
- **What changes in 2027:** agents will buy media (AdCP, Olyzon), and ads will live inside AI answers. Every one of these needs a brand-rule check and a human YES before money moves. Brand Guard is that layer, and it starts with small brands.

## 7. Corrections to earlier notes
- Absurd funding: X says $5.3M (https://x.com/withabsurd/status/2130711279241412790), and another source says $500K. Do not quote a number on stage.
- Creia: no source says it is run by AI agents beyond the event bio. Do not claim it.
- The Base44 rubric is from the Latinos x AI NYC Devpost page (Oct 2026). That event was Base44-sponsored, but this event may use another rubric.
- Do not claim a match between the X billed clicks and visits (those ads had no UTM tags).

## 8. The stadium swarm: who sits there, and how 1,000 agents rate an ad

### Who already does this (copy the concept, not the brand)
- **Artificial Societies (YC W25, London):** "Reach" simulates your LinkedIn audience, so you can test a post before you publish it (https://x.com/ycombinator/status/1896576297003807005). It also has "Focus Groups" (https://x.com/societies_ai/status/2104934621750137316) and says it uses "three million AI people" (https://x.com/pukerrainbrow/status/2097929069992235490). It works for LinkedIn posts, not for ads with brand rules and a human YES.
- **MiroFish:** an open-source swarm engine. A viral article (534K views) calls it "simulating it with 1,000,000 AI agents" (https://x.com/Mr_Buzzoni/status/2033464748503683275). It is built on **OASIS by CAMEL-AI** (https://github.com/camel-ai/oasis, arXiv 2411.11581, up to 1M agents). Critics call it "just a chatbot in a fancy suit" (https://x.com/AleiahLock/status/2034933878968705503), so show real proof.
- **Corey Ganim:** "AI agent focus groups," with 13 personas who act as your ideal customers (https://x.com/coreyganim/status/2060107343950745917).
- **Eric Seufert, Dec 6 2026:** "Creative pre-testing may be the most popular use case for AI-enabled tools among marketing teams right now." The open question is how much real human data you need to calibrate a synthetic audience (https://x.com/eric_seufert/status/2129611318994866573). **Our answer:** the real QR clicks from the room calibrate the swarm live.
- Accuracy warning: vendor-reported synthetic persona accuracy is about 48% to 88% (https://listenlabs.com/articles/best-ai-persona-simulators-ad-testing/). Say "screen first, then confirm with real clicks."

### Swarm design (1,000 seats + 6 field judges)
- **The 1,000 seats** are generated from a mix of traits: age, country, platform (Instagram, TikTok, X, ChatGPT), interests, attention style (fast scroller or reader), skepticism, and budget.
- Each stadium **section is one audience group**, for example Gen Z gamers, cricket fans, tennis players, parents, skeptics, and India or US. If a whole section turns red, the ad loses that group.
- **Each seat does 4 tasks for each ad:**
  1. **Stop:** Would I stop scrolling in the first 2 seconds?
  2. **Get it:** Do I understand what this is?
  3. **Trust:** Does it feel real, or like AI slop or a scam?
  4. **Act:** Would I click or play? Give one short quote.
- **The 6 field judges** stand on the pitch, not in the seats. Each one has one job:
  - Brand Guard checks the brand rules.
  - Meta Policy checks the platform rules.
  - ChatGPT Rewrite Check: if ChatGPT rewrites this headline, is it still on-brand?
  - Hook Coach reviews the first line.
  - Claims Check looks for any false or risky claim.
  - Bot Watch checks the real clicks.
- **How to run 1,000 cheaply:** do not make 1,000 separate calls. Use about 20 parallel calls, and have each call rate 50 seats in one JSON reply. That takes about 20 to 40 s and costs a few dollars with a small model.
- Call the model from a Base44 backend function with your own API key in secrets, so that Base44 integration credits do not run out.
- **Live calibration:** the swarm predicts, for example, "34% would click." The judges scan the QR code, and the real room rate shows next to the prediction. This answers Seufert's question on stage.
