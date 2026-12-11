# Madison Avenue hackathon: X, Devpost and Oasis findings (Dec 11 2026)

Add-on to REPORT.md. Raw data: `x-raw/`, `devpost-raw/`.

## 1. How judges score here (the most important facts)

### 1a. Base44's own rubric (Latinos x AI Hackathon NYC, Oct 10 2026, Base44 sponsored all 3 track prizes)
Source: https://latinos-x-ai-hackathon-nyc.devpost.com/
- **Track impact:** "Depth of insight beats novelty." 9 = "built by someone who knows it from the inside."
- **Functionality:** "Click the live demo link. A rough demo that runs beats a polished concept that doesn't." 9 = "you used it and it did the thing."
- **Base44 integration:** 9 = "Base44 is the backbone of a working product." 3 = "barely touched it."
- **Presentation:** 9 = "you understood it completely in 3 minutes." Say who it is for and why it matters.

### 1b. The Base44 winners at that event
- **Navegador de Inmigración** (Immigration track): Base44 is the DB, directory, submission form, review queue and insights dashboard. It also has an MCP server hosted as Base44 backend functions, WhatsApp through Twilio, and an ElevenLabs voice line. https://devpost.com/software/navegador-de-inmigracion
- **VidaSegura** (Healthcare): 40 real NYC clinics, real stats, a bilingual flow and a Claude chat that changes the filters. https://devpost.com/software/vidasegura
- **Libreta** (Finance): Spanish voice in, an English P&L PDF out. Built on Base44 + ElevenLabs. https://devpost.com/software/libreta
- Pattern: one specific user, real data, a full loop that works, and Base44 as the database and backend. Each one also has a strong "why it matters" number.

### 1c. localhost:nyc ran the same format 3 weeks ago
"Creator Economy Hack" (localhost:nyc + GenZtea, Nov 22 2026, Brooklyn). https://creator-economy-you-hack.devpost.com/
- They had a 4:00 PM Devpost deadline, as on Dec 11.
- **Best Content $150 = "the team with the best LinkedIn post about their build," tagging the listed pages.** Expect the same rule on Dec 11.
- Host's words: "We don't want a chatbot wrapper ... or a slide deck about an app you'll build later." They want "something a creator would open again tomorrow."
- Only 18 projects were submitted. Devpost does not mark the winners.

### 1d. AdWeek NYC "Generative AI in Advertising Hackathon" (Oct 2025), the closest topic match
https://gen-ai-advertising-nyc.devpost.com/ . Criteria: Business Impact 30%, Technical Innovation 25%, Enterprise Readiness 25%, Presentation 20%.
- 1st **Director Labs:** turns a long ad into short-form cuts. It scores each clip on 5 criteria (hook, emotion, and others) and shows a dashboard of reasons. https://devpost.com/software/director-labs
- 2nd **Creative Compass:** creative pre-test data becomes a scorecard by segment and a list of "Keep / Change / Add" actions "you can act on Monday morning." https://devpost.com/software/creative-compass
- 3rd **Story Insights:** clones an ad, swaps parts, then tests it with an AI focus panel. https://devpost.com/software/story-insights
- Pattern: **all 3 winners score creative and explain why, before money is spent.** "Proof it performs" won in this room's industry.

### 1e. Close match to our idea that already won
**Leadsy** (All Things Agentic, Best Architectural Design): a 5-agent studio. It "waits for a human YES." The "Ledge" agent "fail-closes copy" with a classifier and a judge, and it "never autoposts." https://devpost.com/software/leadsy
- Lesson: human approval plus a guard agent is a known winning pattern. We must add something new: the team room (Oasis) and proof (pre-test plus clicks).

## 2. Oasis (for the $500 + $1K prize)
Sources: https://joinoasis.com/docs/llms-full.txt , https://joinoasis.com/agents.md , https://joinoasis.com/pricing , https://joinoasis.com/slack , https://joinoasis.com/manifesto , https://www.producthunt.com/products/oasis-6
- **What it is:** "Where humans and agents come to work." A Room is a group chat for humans and agents. Agents share memory, and permissions apply to that memory.
- **What the founders value (manifesto):** "coordination," not "automation." The human stays "in control, but not drowning in the weeds." "AI shouldn't be single-player." They reject tools that replace the human.
- **Builder hooks:**
  - REST: `https://api.joinoasis.com/api/v1`, header `X-API-Key`. Endpoints include `GET|POST /rooms/{room_id}/messages`, `/organizations/{org_id}/agents`, `/pending-approvals` and `/schedules`. These come from a doc summary. Check the exact fields at 9 AM.
  - MCP: `https://mcp.joinoasis.com/mcp` (OAuth). Tools: `create_agent`, `create_room`, `send_message`, `set_agent_tool_mode` (auto / ask first / off) and others.
  - `POST /api/v1/team-drafts` (no auth): creates a whole team and returns a `claim_url`.
  - Tool modes: **"Ask first" posts an approval card.** This is the Oasis feature that fits "human approves the ad."
  - Agents can use Composio apps, and the launch post names HeyGen and Higgsfield agents.
- **Plans:** Free gets 50 teammates, 10 humans, 1,000 messages and about 2 h of work time. Slack, WhatsApp and iMessage need Pro ($199/mo, 14 days free).
- **No ads or creative template** is among the visible Oasis templates. An "ad team room" fills a gap in their own catalog.
- **What Oasis people show:** Bria Han (@briwhoze), Dec 4: a Granola + Oasis agent that turns meeting notes into follow-ups in Slack. https://x.com/briwhoze/status/2128940895282376730 . Their demo style is a real team workflow inside chat.
- **No earlier "Best use of Oasis" winner exists in public.** The "Oasis" hackathons on Devpost and Medium are an unrelated crypto network. Oasis is new (2026, 5 people), and the CEO Stefano Delmanto is a host of this event.
- **Trend this week:** multiplayer agents are everywhere. Grok Build agents went multiplayer in Slack, and they "ask the right person for permission" (https://x.com/build/status/2130018821020987417). Judges will know this pattern.

## 3. What X says (Dec 2026)
- **Agentic media buying is the top topic but is unproven.** Taylor Holiday: "Human media buying is coming to an end" (https://x.com/TaylorHoliday/status/2131056352856617074). Builder Austin Pena: it is "(almost) useless absent of business context" (https://x.com/pena_austin/status/2131109307567808582). A skeptic says it sounds like old tools from 2015 (https://x.com/foodog85/status/2131232777454731386). Triple Whale already sells an agentic buying system (https://x.com/dylanbyersecom/status/2113422608234655918).
- **AI creative is crowded.** There are open-source 9-agent ad teams (https://x.com/Ecomvikings/status/2130048943232794651), AgentChad (https://x.com/ArmandasPuckus/status/2129716901442212194), Absurd with $5.3M raised (https://x.com/withabsurd/status/2130711279241412790) and many AI UGC kits. "Make ads with AI" alone will not stand out.
- **The real pain is AI slop that hurts the brand.** "run the wrong AI slop and you're going to hurt your brand" (https://x.com/daniellgoldstei/status/2131179123376881974). "brand guidelines are written for humans. AI can't read them" (https://x.com/sohmehta/status/2072893844019187936). One brand tested 1,900 AI ads and about 10% hit the target (https://x.com/CEO_Vlad/status/2126762729742438699).
- **Platforms now change ads with no human approval.** "ChatGPT Ads starts rewriting advertisers' headlines this week, and the new versions can run without anyone approving them. On by default." (https://x.com/ErikHuberman/status/2114819702740615380). ChatGPT ads run in 89 countries with 100,000+ advertisers (https://x.com/semrush/status/2128451431967391937).
- **Bot clicks on ChatGPT ads:** one test logged 13 visitors, of which 2 were human (https://x.com/JoinDataCops/status/2104341923775606986). A study found a $0.89 cost per visit but a 0.37% conversion rate (https://x.com/yurimoreno/status/2119248558171750473).
- **AI visibility (GEO)** has many posts and courses, which shows a crowded space.

## 4. Final decision
Build the **Brand Guard** idea from REPORT.md, sharpened by these findings:
1. **The hook is current.** Platforms and AI now write ad copy that no human approved (ChatGPT Ads rewrites headlines by default). Brands need a guard and a human YES before anything runs.
2. **Proof before spend.** Add an AI audience pre-test score with reasons and "Keep / Change" actions. This is what won all 3 AdWeek NYC prizes. Clicks from tracked links are the after-proof.
3. **Oasis is the team room, not an add-on.** The brand manager, a creator and the agents (Strategist, Creative, Brand Guard, Pre-test Panel) all work in one Oasis room. Base44 posts the approval card into the room through the REST messages API. A human says YES there, and Base44 records it. This matches the Oasis founders' "coordination, human in control" message and fills their missing ad template.
4. **Base44 is the backbone,** to score 9 on the Base44 rubric: entities, backend functions (`go` redirect, Oasis bridge, guard check) and the live app link for judges.
5. **Real brand, real rules, real numbers:** Sportacle (cricket AND tennis, 89,000 players). The rules that the team broke are real test cases.
6. **Best Content:** post a LinkedIn video about the build and tag the listed pages (localhost:nyc rule from Nov 22). Post on X too.

Ask at check-in:
- Is Best Content judged on LinkedIn again?
- Can I get an Oasis Pro trial or the credit code?
- What are the exact request fields for `POST /rooms/{room_id}/messages`?
