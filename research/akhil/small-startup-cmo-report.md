# Madison Avenue hackathon: the small-startup reach problem and the idea to build

## 1. The answer

The biggest pain for small startups is distribution. Founders say that building is now easy, but nobody finds the product (https://news.ycombinator.com/item?id=47600935, https://hn.algolia.com/api/v1/items/48905763). The next pains are these: community channels ban founders, ads and SEO cost too much, and AI-made creative is generic. Money goes to tools that track AI-search visibility and to tools that make AI video ads. Nobody sells a cheap way to check creative before it runs and to put one human in control of what agents publish.

Build **Brand Guard**, made sharper for the Oasis prize. It checks every ad variant against the brand's rules and quotes each break. It scores each variant before spend. A human says YES in an Oasis room, and the app then shows tracked clicks. The official Creative Department track says "AI creative with taste, brand guardrails, and proof that it performs" (https://luma.com/media-hack-nyc). Brand Guard matches that text almost word for word. Keep Launch Room (approved community replies) as the second choice. Build it only if an organizer says at 9 AM that it is on-theme.

## 2. Ranked recommendations

### R1. Build Brand Guard as "the human YES before an AI ad runs"

**What it is.** A founder pastes a brief, brand rules and a product URL. Then the app does these steps:
1. Agents write 4 to 6 ad variants.
2. A guard agent checks each variant against the rules and quotes each break.
3. An audience pre-test agent gives each variant a score and a reason.
4. The variants that pass go to an Oasis room for a human YES.
5. Approved variants get tracked links, and the clicks come back live.

**User.** A seed-stage founder or a solo marketer (1 to 20 people) who uses AI to make ads but has no brand team.

**Who pays and how much.** This is a hypothesis with no data on what customers will pay: about $99 a month per brand. Here are the anchors:
- Okara AI CMO costs $99 a month (https://www.digit.in/features/general/okara-ai-cmo-explained-the-autonomous-marketing-agent-for-startups.html/amp).
- Arcads starts at about $110 a month (https://dupple.com/reviews/arcads-ai).
- Managed creative testing starts near $5,000 a month (https://www.growthmentor.com/blog/creative-testing-with-small-ads-budget).

Small agencies can be a second payer. Augmentum's model is about 60% affiliate-led, so tracked results matter to that kind of payer (https://www.netinfluencer.com/sambhav-chadha-breaks-down-augmentum-media-playbook-for-health-wellness-brands/).

**Why now.** On Oct 30, 2026, ChatGPT Ads turned on "creative enhancements" by default. The system can rewrite headlines, change images and change the destination URL. There is no preview of each variant (https://www.searchenginejournal.com/chatgpt-ads-turns-on-automatic-ad-changes-by-default/, https://help.openai.com/en/articles/20001614-creative-enhancements-for-chatgpt-ads). ChatGPT Ads has tens of thousands of advertisers and CPMs near $25, so small brands now use it (https://openai.com/index/expanding-access-to-ai-with-chatgpt-ads/, https://digiday.com/marketing/everything-is-coming-down-chatgpt-ads-are-getting-cheaper). This also connects Brand Guard to the "Ads After Search" track.

**Why it wins each prize.**
- **Overall ($1K).** It fits the track text. It uses a real first customer: Sportacle has rules it broke before ("cricket AND tennis", "89,000 players", no em dashes). It also has a real proof that paid clicks do not equal customers: a small budget for several thousand X clicks, about $0.80 per finished match and near-zero day-1 retention from paid. Base44 is the backbone: the entities, the functions, InvokeLLM and GenerateImage.
- **Best use of Oasis ($500).** The human-in-control step is real work in the room, not decoration. Oasis is run by ex-Palantir forward deployed engineers (https://speedrun.a16z.com/companies/oasis). Their docs make "Ask first" the default for writes (https://joinoasis.com/docs/llms-full.txt).
- **Best Content ($150).** A 60 to 90 s video can show one red variant with the quoted rule break, a "Fix" click, the YES in Oasis and a judge's phone click that appears on screen.

**Judge fit (inferred from the judges' companies only).**
- Olyzon sells agentic media buying, and its success depends on guardrails (https://ppc.land/olyzons-ai-agents-now-shift-ctv-budgets-across-4-dsps-in-live-buys/).
- Augmentum wants tracked results.
- Past ad-hackathon judging scored business impact, technical innovation and enterprise use (https://luma.com/g2b923qq).

**Honest risk.** AI ad generation is crowded: Creatify has $9M ARR (https://sacra.com/c/creatify), and Absurd is YC Fall 2025 (https://www.ycombinator.com/launches/OcY-absurd-ai-ads-powered-by-agents-and-creatives). Leadsy, a studio with a guard agent and a human YES, already won a prize at another hackathon. So do not pitch generation. Pitch the check, the approval and the proof. Arcads reviews complain about quality, credits and billing (https://www.trustpilot.com/review/arcads.ai?page=6). No tool we found sells the approval layer.

**Confidence:** medium. **Effort:** medium.

### R2. Launch Room, only if an organizer confirms that it fits a track

**What it is.** A founder types a product URL. Agents find live Hacker News threads where buyers talk. They draft replies in the founder's voice. The Brand Guard check runs on each reply. A human says YES in Oasis, and each approved reply gets a tracked link.

**Why it is second.**
- The pain evidence is the strongest of all ideas. Distribution is the top pain, and founders get banned on Reddit (https://www.indiehackers.com/post/i-got-banned-from-reddit-9-times-promoting-my-startup-heres-every-mistake-that-caused-it-132c0ec5f3).
- Unapproved agent posting is punished in public. Astral got press coverage for Reddit spam (https://futurism.com/startup-spams-reddit-slop). Reddit catches 25,000 spam items a day (https://thenextweb.com/news/reddit-ai-marketing-slop-geo-crackdown).
- But it is organic distribution, and the event is about advertising and media. No track names it.
- Okara already sells Reddit and HN thread-finding with drafted replies for $99 a month.

My internal scorecard gave Launch Room 29 and Brand Guard 27. That gap is inside the scoring error. The official track text now breaks the tie for Brand Guard.

**Confidence:** low on track fit. **Effort:** medium. Launch Room uses the same guard step, so no work is lost if you switch.

### R3. Keep Clip Room in your pocket as an answer to judge questions, not as a build

Clipping pays about $1 per 1,000 views, so 1M views cost about $1,000 (https://contentrewards.com/articles/how-much-do-clippers-make). Paid social costs $25 or more per 1,000 impressions, according to one blog. Polymarket's reach came from clippers (https://www.techbrew.com/stories/polymarket-fake-bets-social-media-virality). The UGC judge and the influencer-agency judge will care about this.

Clip Room is not the build, because a 6-hour build has no live view-data API and the payouts would be simulated. Use one line in Q&A: "Next, the same YES gate checks clipper and creator content."

**Confidence:** medium. **Effort:** large.

### The pains, ranked by how often founders mention them and how strong the words are

| Rank | Pain | Evidence |
|---|---|---|
| 1 | Distribution and first customers | Many HN comments, for example "Distribution is the hardest rn" (https://hn.algolia.com/api/v1/items/48905763, https://hn.algolia.com/api/v1/items/48342342) |
| 2 | Channel bans and noise | Reddit bans and shadowbans, cold email goes to spam (https://www.indiehackers.com/post/we-got-shadowbanned-on-reddit-blocked-on-quora-kicked-out-of-discord-servers-and-we-still-dont-know-where-our-users-are-5b625d090c) |
| 3 | Ads and SEO cost too much | "ads ... are too damn expensive", "SEO is impossible if you just started" (https://hn.algolia.com/api/v1/items/43396397) |
| 4 | Content gets few views | LinkedIn reach is down, based on vendor data only (https://echai.ventures/gtm/r/richard-van-der-blom-the-state-of-linkedin-in-2026--t5-gtm-r166) |
| 5 | Agency waste | One case: a $4k-a-month SEO agency, traffic up 200%, revenue up 0 (https://www.producthunt.com/p/general/paid-an-seo-agency-4k-mo-for-6-months-they-increased-our-traffic-by-200-and-our-revenue-by-0) |
| 6 | AI search sends buyers to competitors | One founder post (https://www.indiehackers.com/post/chatgpt-kept-recommending-my-competitors-so-i-spent-a-month-learning-why-8C7b6FgFob16RdVE35eU) |
| 7 | UGC cost | Vendor prices only: about $154 to $190 per video (https://collabstr.com/influencer-price-calculator/usergeneratedcontent) |
| 8 | Attribution | No first-person quotes found |

### The demo story (3 minutes)

1. **Pain (20 s).** "We spent a small budget on X ads and got several thousand clicks, but almost none came back the next day. Organic reels built 89,000 players. AI now writes your ads, and since Oct 30, ChatGPT rewrites them by default with no preview."
2. **Input (20 s).** Paste a brief and the brand rules. Use Sportacle, or ask a judge for their brand.
3. **Variants (30 s).** Six variants appear. Two are red, and each shows its quoted rule break. Example: "says 'cricket' alone: rule 1 needs 'cricket and tennis'". Click "Fix", and the variant turns green.
4. **Score (20 s).** Each variant shows a pre-test score with a reason.
5. **Oasis (40 s).** The approval card appears in the Oasis room. A human taps YES on screen. The Base44 status changes to Approved.
6. **Proof (30 s).** A judge scans the tracked link on a phone. The click appears on the Results screen.
7. **Business (20 s).** The user, the price hypothesis of $99 a month, and the next step: the same gate for creator content.

### Build plan (6 hours)

Plan to finish by 4 PM. The official page says the build runs 9 AM to 6 PM, so confirm the deadline at check-in.

| Time | Work | Check |
|---|---|---|
| 9:00–9:30 | Ask the organizers 3 questions: track fit, the deadline, and the Best Content rule. Get an Oasis API key. | You have written answers. |
| 9:30–10:00 | Test the Oasis REST path. Send `POST /rooms/{id}/messages` from a Base44 function, with the key in a Base44 secret (https://docs.joinoasis.com/api.md). Test one GenerateImage call. | A message appears in the room. |
| 10:00–11:00 | Make the entities: Brand, Rule, Brief, Variant, GuardCheck, Approval, TrackedLink, Click. Make the layout. | The app saves a brief. |
| 11:00–12:30 | Write the generation function with InvokeLLM and a JSON schema. Write the guard function that quotes each break, and a "Fix" action. | The demo brief gives one red variant. |
| 12:30–13:15 | Write the pre-test score with a reason. | Each variant shows a score. |
| 13:15–14:30 | Build the Oasis loop (see below). | One real YES flips the status. |
| 14:30–15:15 | Write the `/go` redirect function with UTM tags. Log each click and show the Results screen. | A phone click appears live. |
| 15:15–15:30 | Freeze the code. Record a fallback screen video of the full flow. | Not applicable |
| 15:30–16:00 | Record the 60 to 90 s LinkedIn video and submit. | Not applicable |

**The Oasis loop:**
1. A Base44 function posts the approved draft to the room and mentions an Oasis teammate.
2. The teammate has a connected publishing tool, for example Slack or email, set to "ask" mode. The tool posts the "Ask first" card.
3. A human approves the card in the room.
4. Base44 polls `GET /organizations/{org_id}/pending-approvals` for `status` and then makes the tracked link.

The docs show no API for a custom approval card and no webhook, so the app must poll (https://docs.joinoasis.com/tool-reference.md).

### Pitch skeleton

"AI makes ads fast, and now ad platforms rewrite them by default. Small brands have no brand team to say no. Brand Guard checks every variant against your rules and quotes each break. It scores the variant before you spend. It puts one human YES in an Oasis room before anything runs. Then it proves the result with tracked clicks. Our first customer is our own game, Sportacle, with 89,000 players in cricket and tennis. We pay for AI creative, and we learned that cheap clicks are not customers. The price is $99 a month per brand. We will test that with five founders this week."

## 3. What the best products do

- **Profound** tracks brand visibility in AI answers. It raised about $335M, with a $180M Series D at $1.8B (https://siliconangle.com/2026/09/15/profound-raises-180m-to-boost-brands-visibility-in-ai-services/). **Peec AI** passed about $10M ARR (https://techcrunch.com/2026/05/23/peec-one-of-berlins-rising-startups-more-than-doubled-annualized-revenue-in-months-to-10m-sources-say/). Vendor blogs say these tools track but do not fix (https://writesonic.com/blog/ai-visibility-monitoring-vs-execution).
- **Creatify** turns a product URL into video ads with credit pricing. It has $9M ARR and a $15.5M Series A (https://www.businesswire.com/news/home/20250528506486/en/Creatify-Crosses-$9M-ARR-Raises-$15.5M-Series-A-to-Launch-the-First-End-to-End-AI-Ad-Agent-for-Video).
- **Arcads** sells AI UGC actors. Its Trustpilot score is about 2.5 of 5, and the complaints are about credits, glitches and billing.
- **Okara** costs $99 a month. It runs SEO audits and GEO tracking, finds Reddit and HN threads with drafted replies, and has an X agent.
- **Render AI (YC W27)** sets a budget and then makes and runs ads across Meta, Google and streaming TV. It reportedly has $2M ARR, from one secondary source only (https://www.arr.club/signal/render-ai-hit-2m-arr-and-raised-2m-in-yc-winter-2027-batch).
- **Content Rewards** (spun out of Whop) pays clippers about $1 to $5 per 1,000 approved views. It takes a 10% fee (https://contentrewards.com/about).
- Other funded agentic-marketing companies: Ploy ($27M seed), JustAI ($17M), Kana ($15M) and Agentio ($40M creator marketplace) (https://techcrunch.com/2025/11/18/agentio-secures-40-million-from-forerunner-as-it-scales-its-creator-marketplace-beyond-youtube/).

**The gap.** No product we found sells a cheap pre-spend check combined with a human approval gate and proof of results for small brands.

## 4. Where the evidence disagrees, and what we do not know

**Where the evidence disagrees:**
- **The deadline.** The brief says the build ends at 4 PM. The official page says 6 PM.
- **The Best Content rule.** No source confirms the "LinkedIn post" rule. Another NYC hackathon (Ship it) paid $500 for the best event post (https://luma.com/adhpncq5).
- **The Base44 rubric.** The rubric in the brief is not verified. The Base44 Demo Day page only says that founders share progress, traction and demos (https://luma.com/zufv8xla). It states no judging criteria.
- **Absurd funding.** The brief says $5.3M. The only source we found lists $500K.
- **Polymarket views.** Sources give 600M, 500M+ and about 140M.
- **Creia.** No source says that Creia is run by AI agents.
- **CPMs.** Sources differ by up to 10x. Quote one source per number.
- **Reddit.** Some posts say Reddit gives bans and no customers. Others say helpful replies work.

**What we do not know:**
- Whether founders will pay for Brand Guard, and how much.
- Whether an Oasis teammate can call a Base44 function directly.
- Whether Reddit `.json` works. It is reported blocked since May 2026 (https://dev.to/tonywangca/why-reddit-blocked-unauthenticated-json-in-2026-and-how-to-still-get-reddit-data-58b9). Use HN Algolia.
- Whether pre-testing reliably cuts wasted spend. The Kantar link from creative quality to profit is vendor data (https://kantar.com/inspiration/advertising-media/the-art-of-proof-how-creative-quality-drives-profit).
- The judges' own public statements.

**A correction to our earlier report.** The Aug 12 to 14 X ads had no UTM tags. So do not claim to match billed clicks to visits.

## 5. Cheap experiments

1. **At 9:00, ask three questions.** Does Brand Guard or Launch Room fit a track? What is the deadline? What is the Best Content rule? (Cost: 5 minutes.)
2. **At 9:30, test the Oasis approval path.** Send one REST message, trigger one "ask" tool call, then poll `pending-approvals`. If the card does not appear, show the YES as a room message plus a Base44 button. Tell the judges that the button is a fallback. (Cost: 30 minutes.)
3. **Run the guard on our own past copy.** Paste old Sportacle posts and ad text. Confirm that the guard catches the known breaks ("cricket" alone, missing "89,000 players", em dashes). This gives a real proof slide. (Cost: 20 minutes.)
4. **During the build, test the price.** Ask 5 founders in the room: "Would you pay $99 a month for this?" Put the count in the pitch. (Cost: 15 minutes.)
5. **After the event, run one paid test with tracked links.** Run a small X test with UTM tags on each approved variant. Measure finished matches per dollar, not clicks. (Cost: about $20 to $50.)