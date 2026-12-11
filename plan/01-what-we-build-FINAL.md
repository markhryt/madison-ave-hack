# Brand Guard Arena: what we build today (FINAL plan)

**For:** Akhil and Mark
**Event:** Madison Avenue: The Media and Advertising Hackathon (localhost:nyc + Plug and Play + Base44 + Oasis)
**Date:** Friday, Dec 11 2026
**This file replaces all older plans.** If anything conflicts, this file wins.

---

## 0. The 30-second version

- **Track:** 4, The Creative Department: *"AI-made ads with brand guardrails and proof that they perform."*
- **The problem (the organizers' own words):** *"Brands can now make endless ads but can't tell which ones work."*
- **What we build:** an AI creative team for small brands. It:
  1. checks a video ad against the brand's rules;
  2. checks it against Google's rules for ads that work;
  3. tests it on a 3D stadium of 1,000 AI viewers built from the brand's target audience;
  4. **edits the video by itself** until the stadium turns green;
  5. asks a human for a YES in the Oasis team room;
  6. proves the result with real clicks from the people in the room and a real Instagram post.
- **One line for the stage:** *"Other tools tell you your ad is bad. Ours fixes it, tests it on your audience, waits for your YES and proves it with real clicks."*
- **Prizes we go for:** 1st overall ($1,000), Best use of Oasis ($500 + credits), Best use of VEED (credits + Pro), Best Content ($150).

---

## 1. The event rules (from the website, read today)

### 1a. Schedule
| Time | What |
|---|---|
| 10:00 | Kickoff, Base44 and Oasis walkthrough |
| **10:30** | **Hacking begins** |
| 1:00 | Lunch (eat while we build) |
| **4:00 PM** | **Submission deadline. Late = not judged.** |
| 4:15 | Judging |
| 5:30 | Final round: top 5 teams demo live |
| 6:00 | Winners |

We have about **5.5 hours** of build time.

### 1b. Rules that affect us
- Build on **Base44**, and **Oasis must be a core part of the product.** This is a rule, not only a prize.
- **All code must be written today.** Research done before is fine. So we generate the 1,000 personas today, inside the app.
- Teams of 1 to 4. At least one person in the room for the demo.
- Submit a **published Base44 app link** (or a public GitHub repo).
- AI coding tools are allowed. The idea must be ours.

### 1c. Judging (each part is 25%)
| Criterion | What judges ask | Our answer |
|---|---|---|
| **Design** | Is it clear? Fast to value? Can the user see how it works? | The 3D stadium shows the crowd at work. The user sees it go from red to green after the fix |
| **Uniqueness** | Can only AI do this? Is it specific and surprising? | A crowd built from your own target audience, an AI that edits the video, and live clicks from the room |
| **Technical** | Does it work live, on real data, not a mockup? Does it handle bad inputs? Do Base44 and Oasis do real work? | A real Sportacle reel, real brand rules, real QR clicks, a real Instagram post. Clear errors for bad inputs |
| **Business** | A company, not a project: a real customer, a market, money? | Small brands and creators. Sportacle is customer zero. A monthly subscription |

**Their warning:** *"If an ad agency would look at your demo and say 'we already do that,' pick a harder problem."* An ad score alone fails this test. Our full loop passes it.

### 1d. What the submission form needs
1. Project name, track, team name.
2. Description, 50 to 300 words (draft in section 13).
3. **Demo video (Loom)** that shows the product working live.
4. **Published Base44 app link.**
5. How Base44 and Oasis do real work (draft in section 13).
6. SDKs used: Base44, Oasis, VEED.
7. Who the customer is and how we make money.
8. Optional: the LinkedIn post link (for Best Content) and a cover image.

### 1e. Codes (on the event Resources tab)
- **Base44:** a Builder plan coupon. Redeem it at once.
- **VEED API:** $25 of credits, **first 80 people only, Dec 10 to 12.** Redeem it now at https://api.veed.io ("Get credits"). Docs: https://api.veed.io/docs
- Discord for questions: https://discord.gg/pQ4n34ukm

---

## 2. The problem, in simple words

1. **AI makes ads now, and it makes too many.** A small brand can make 50 ads in an hour. It cannot tell which ones are good.
2. **Testing costs money.** To learn which ad works, you pay for views first. Small brands cannot pay to test 50 ads.
3. **AI ads break brand rules.** AI writes "cricket game" when the brand says "cricket AND tennis." It makes things up.
4. **The platforms change ads with no approval.**
   - Since Oct 30 2026, ChatGPT Ads rewrites headlines and images by default, and advertisers cannot preview each version.
   - Meta's AI turned a dress into pants in a live ad.
   - Nobody asks the brand.
5. **There is no proof before spend.** The brand learns what failed only after the money is gone.

**Who has this problem:** the founder or the one marketer of a small brand (1 to 20 people). There is no brand team and no research budget.

---

## 3. What we build (the 6 steps the user sees)

### Step 1: Brief (in Oasis or in the app)
The user writes one line in the Oasis team room, or in the app:
> *"Holiday reel for Sportacle. Target: Gen Z cricket fans in India. Instagram."*

They upload one video (the reel) and their brand rules.

### Step 2: Brand Guard (are we on-brand?)
- The AI checks the video's words, on-screen text and spoken words against the brand rules.
- Each break shows: the exact words, the rule, the fix.
- Example: *"'best cricket game' breaks the rule 'always say cricket AND tennis.'"*
- A red badge blocks the ad until it is fixed.

### Step 3: ABCD Coach (is it built like ads that work?)
- Gemini watches the video and answers Google's ABCD questions (from Google's open-source ABCDs Detector, Apache-2.0).
- **A, Attention:** story with rises and falls, sound, on-screen text, tight framing, human voice, talks to camera.
- **B, Branding:** brand shown in the **first 5 seconds**, brand said out loud, brand colors, product close-up.
- **C, Connection:** people on screen, casual language, humor, real use of the product.
- **D, Direction:** a call to action in text and in voice, an offer.
- **Shorts extras:** vertical 9:16, made for short form, user-generated style, emoji.
- Each check gets yes or no + a reason + a timestamp.
- Google cites a Kantar study of 11,000 ads: ads that follow the ABCDs had a **predicted** 30% lift in short-term sales likelihood. Say "predicted." Kantar's model made the number. Nobody measured it in real sales.

### Step 4: The Arena (will this audience like it?)
- A 3D night stadium with **1,000 AI viewers**, **built from the brief's target audience** (section 4).
- The video plays on the big screen. Each seat glows:
  - **green** = would watch and act;
  - **grey** = neutral;
  - **red** = would swipe away.
- Short quotes float up from seats: *"bro this is cricket with your hands, sending to Rahul."*
- Each stadium section is one audience group. If a whole section goes red, the user sees at once which group the ad loses.
- A score panel shows: % would swipe in 2 s, % watch to end, % send to a friend, % act, plus the top reasons.

### Step 5: autoFix (the AI edits the video)
- The agent turns each failed check and each low crowd score into an edit (section 6).
- **Gemini decides what to change. VEED makes the edits.**
- The new cut plays in the **same stadium**. The seats turn from red to green. This is the moment the judges remember.

### Step 6: Human YES in Oasis, then proof
- The agent posts the final cut to the Oasis room as a card. A human taps **YES / NO / Change it** (section 7).
- After YES, the app makes a tracked link and a QR code.
- **Proof 1, the room:** at the demo, everyone scans the QR and picks the ad they would tap. Each phone lights a **gold seat** in the stadium, live.
- **Proof 2, the real world:** the approved reel goes live on Sportacle's real Instagram at about 12:00. At 3:30 we show its real numbers next to what the crowd predicted.

---

## 4. The 1,000 AI viewers (what they really are)

### 4a. The honest truth
- They are **not** 1,000 separate minds. They are AI models that read 1,000 different **persona cards**.
- One AI call rates 50 cards at once. 20 calls run at the same time. It takes about 20 to 40 seconds.
- On stage, say: **"1,000 viewers built from your real audience, rated by AI."** Never say "1,000 independent agents that think for themselves." Technical judges will ask.

### 4b. The crowd is built from the target audience
Each brief builds a **new** stadium:
- **60% core target (600 seats):** exactly the people in the brief.
- **25% nearby audiences (250):** people the ad may also reach.
- **15% outsiders and skeptics (150):** random scrollers who hate ads.

Why not 100% target? Meta and TikTok often show ads wider than your target, and the skeptics stop the AI crowd from being too nice.

**Example:** Brief A, "Gen Z cricket fans, India, Instagram":

| Section | Seats | Who |
|---|---|---|
| Cricket fans, India (core) | 600 | 16 to 24, Android, Instagram, watch IPL |
| Mobile gamers (nearby) | 150 | 14 to 22, play mobile games |
| Fitness (nearby) | 100 | 18 to 30, home workouts |
| Skeptics (outsiders) | 150 | hate ads, quick to say "scam" or "AI slop" |

Brief B, "tennis players 25 to 40, US, TikTok," builds a totally different stadium. The **same ad** can be green in stadium A and red in stadium B. That is the point.

### 4c. One persona card
```json
{
  "seat": 417, "section": "Cricket fans, India",
  "age": 19, "country": "India", "city": "tier-2 city",
  "phone": "Android, mid-range", "main_app": "Instagram",
  "plays": ["cricket"], "scroll_speed": "fast", "trust_in_ads": "low",
  "mood": "bored, late at night",
  "last_3_reels_seen": ["IPL highlight", "meme", "gym video"]
}
```

### 4d. The 4 questions each seat answers
These are the signals the platforms really rank on (Instagram's head Adam Mosseri named watch time, likes and **sends**; X gives a copy-link share 40 times the weight of a like):
1. **Swipe?** Would I swipe away in the first 2 seconds?
2. **Watch?** Would I watch to the end?
3. **Send?** Would I send this to a friend?
4. **Act?** Would I tap and play? Plus one short quote.

```json
{ "seat": 417, "swipe_2s": false, "watch_end": true, "send": true, "act": "play",
  "quote": "bro this is just cricket with your hands, sending to Rahul" }
```

### 4e. How to make the seats really different (research says one AI makes them too alike)
1. **Short, factual cards.** The more text the AI writes for a persona, the further it drifts from real people.
2. **Use 2 or 3 different AI models** if we have keys: for example half the seats on Gemini Flash and half on another model. Different models have different biases.
3. **Give each seat a moment:** mood, time of day, the last reels it saw.
4. **Add randomness** to each call.
5. **Let real clicks set the weights:** a section that predicted the real result well counts more next time.

### 4f. Where the audience data comes from
1. **Best:** the brand's real customers. For Sportacle: the player mix by country and phone.
2. **Next:** the brand's targeting settings on Meta or TikTok.
3. **Weakest:** only the brief text. The app shows a small warning: "audience guessed from the brief."

---

## 5. The 3 roles: who does what

| Who | Job | Do they rate the ad? |
|---|---|---|
| **AI crowd** (1,000 seats) | **Predicts** how the target audience reacts | Yes, a prediction |
| **The human in Oasis** (the brand owner or marketer) | **Decides.** Nothing goes live without their YES | No. They decide. Their YES and NO teach the system the brand's **taste** |
| **Real people** (room QR scans, Instagram viewers) | **Prove** it with real clicks, watches and sends | Yes, with real actions (the truth) |

**Stage line:** *"The AI crowd predicts. The human decides. Real people prove it."*

---

## 6. autoFix: how the AI edits the video

### 6a. How it decides
1. Gemini watches the video and returns **timestamps:** the strongest moment (for example the six), the dead seconds, where the brand appears, and what is said.
2. Each failed check or low crowd score becomes an edit:

| Problem | Edit |
|---|---|
| Many seats would swipe in 2 s, or the story is flat | Move the strongest moment to 0:00. Cut the slow start |
| Brand not shown in the first 5 s | Put the logo or brand name on screen at 0:01 |
| No on-screen text | Burn in captions from the voice |
| Few seats watch to the end | Cut the dead seconds. Trim to 15 to 20 s |
| Few seats would send it | Add a share hook: "send this to the friend who thinks they can bat" |
| No call to action | Add an end card: "Play free at livewebtennis.com" |
| Brand Guard break in on-screen text | Change the text ("cricket" → "cricket and tennis") |
| Wrong shape for the placement | Reframe to 9:16, 1:1 or 16:9 |

3. The agent writes an **edit plan** (JSON) and shows it to the user as a simple list: *"Move 0:07 to 0:00. Logo at 0:01. Captions on. Trim to 18 s."*

### 6b. How it makes the edits
- **VEED API (main):** captions, reframing for each placement, audio clean-up, and finished captioned videos. This also enters us for **Best use of VEED.** Check the docs at 10:30 for the trim and overlay calls.
- **If VEED cannot cut or reorder clips:** use `ffmpeg.wasm` (MIT, runs inside the browser) as an npm package in Base44. That keeps the whole editor **inside our Base44 app**, with no extra server.
- **No Adobe.** Premiere runs only on a laptop, and Base44 cannot call it.

### 6c. Safety plan
- **Make one fixed version before 3:00 PM** and save it. If the live render is slow on stage, play the saved one and say it is pre-rendered.
- If editing fails completely: show the edit plan list without the render. The idea still lands.

### 6d. Only 3 automatic edits today
1. Strongest moment first (hook swap).
2. Brand at 0:01.
3. Captions.

The others in the table are for later.

---

## 7. Oasis: the core of the product (rule + $500 prize)

### 7a. What Oasis is
"Where humans and agents come to work." A **Room** is a group chat for humans and AI agents, with shared memory. The founders' values: "coordination, not automation," the human stays "in control," "AI shouldn't be single-player." (joinoasis.com, docs: https://joinoasis.com/docs/overview)

### 7b. How Oasis is core in our product (both ends of the loop)
1. **The brief starts in Oasis.** The marketer types the brief in the team room. Base44 reads it and starts the run.
2. **The agents report in Oasis.** The "Creative Director" agent posts each finished cut as a card.
3. **The human decides in Oasis.** YES / NO / Change it.
4. **The human steers from Oasis.** "Change it: make the hook funnier" typed in the room makes a new cut, which is tested and comes back as a new card. Oasis is the control panel, not a notification. (Section 7e.)
5. **Oasis remembers the brand's taste.** Every NO and Change note ("too salesy") is saved as the brand's taste and posted to the room's memory. Every later cut follows it. (Section 7f.)
6. **The results come back to Oasis.** At the end: "Ad B got 34 real taps in the room, the crowd predicted 31."

### 7c. The approval card
> **Ad B, cut 2: ready to go live**
> - Brand Guard: passed (fixed "cricket" → "cricket and tennis")
> - The AI changed: moved the six to 0:00, logo at 0:01, captions on
> - Crowd: 71% watch to end, strongest with cricket fans in India
> - Goes to: Instagram, Gen Z India, tracked link
>
> **YES** / **NO** / **Change it**

- **YES:** Base44 saves who approved what and when, makes the tracked link and the QR code.
- **NO + a reason:** saved as taste data ("too salesy"). See 7f.
- **Change it + a note** ("make the hook funnier"): goes back to the agent for a new cut, and the loop runs again. See 7e.

### 7d. Technical notes (check at 10:30)
- REST API: `https://api.joinoasis.com/api/v1`, header `X-API-Key`. Endpoints from a doc summary (check the exact fields): `GET|POST /rooms/{room_id}/messages`, `GET /organizations/{org_id}/pending-approvals`.
- Tool mode **"Ask first"** makes an approval card before an agent acts.
- No webhooks are documented, so Base44 **polls** every 5 seconds.
- **Fallback:** if the card does not work, the agent posts a normal message and the human replies "YES." Base44 reads the reply. Tell the judges.
- Free plan: 50 teammates, 1,000 messages. Ask the Oasis team at the event for help or credits.
- **Confirmed from the API docs (research/05):** rooms, messages, teammates (`/agents`), tasks, workflows, members, `GET pending-approvals`. The API **cannot approve** and has **no webhooks**. The API key **posts as the person who made it**, so the poller must ignore our own card and messages from the key's owner.

### 7e. "Change it" from the room: a judge steers the ad live
**The demo moment:** we hand a judge the phone with the Oasis room open. They type **"Change it: make the hook funnier"**. About a minute later a new card appears in the room with cut 3, its crowd score and what changed. The judge can then tap YES.

**How it works:**
1. `pollApproval` sees a human message after our card that starts with `CHANGE` (also accept "Change it:"). It saves an Approval with decision `change` and the note.
2. The Approvals page sees the new `change` Approval and runs the loop **from the frontend** (functions do not call each other):
   `planFix(variant_id, note)` → `autoFix(edit_plan_id)` → `runArena(new_variant_id)` → `sendToOasis(new_variant_id)`.
3. While it runs, `sendToOasis` first posts a short status to the room: "On it: making the hook funnier. New cut in about a minute." The judge sees Oasis react at once.
4. `planFix` turns the note into concrete steps. A note about the hook becomes a **new opening line**: a caption on screen at 0:00 to 0:02, written by the AI in the brand's voice and checked by Brand Guard. It can also move a different moment to 0:00.
5. The new card says what changed: "New hook: 'Your living room is now a cricket and tennis stadium.' Crowd: swipe 62% → 38%."

**Safety:**
- A free-text note can ask for anything. `planFix` only knows 4 step types (move a moment, new hook caption, logo at 0:01, captions on). Anything else gets the reply "I can change the hook, the order, the logo and captions today. Try one of those."
- If VEED cannot render the caption in time, the app shows the new hook as an overlay on the video in the player, labeled "preview". Tell the judges. The plan, the text and the crowd test are still live.
- The crowd re-test can take 20 to 40 seconds. Fill the wait with the stadium turning seats as ratings arrive.

### 7f. Taste memory: every NO teaches the brand's taste
**The idea:** a NO or a Change note is not lost. It becomes the brand's taste, and the next cut follows it. This is the moat answer: the more a team uses it, the more it knows their taste.

**How it works (no new entity):**
1. The taste list is simply every Approval with decision `no` or `change` and a note, for this brand (Approval → Variant → Brief → Brand).
2. `planFix` and `checkAd` load the newest 10 notes and add them to the prompt: "This brand's taste, from past decisions: 'too salesy', 'no fake hype', 'funnier hooks'. Follow these."
3. `checkAd` adds taste items to the **brand_guard** Check (no new check kind, so no entity change), with the rule written as "Taste: too salesy (NO from Akhil, 2:14 PM)".
4. **In Oasis:** after each NO or Change, `sendToOasis` posts "Saved to Sportacle's taste: 'too salesy'. I'll follow this on every future cut." If we created an Oasis teammate, also add the note to its instructions with `PUT /agents/{agent_id}` (check the field name in the docs first). The room is where the team sees and edits its taste.
5. A small "Brand taste" list on the Brand Kit page shows every saved note, who said it and when.

**Demo line:** "Akhil said NO earlier: too salesy. Watch: the new cut doesn't say 'best ever' anymore, and the card tells you why."

---

## 8. Base44: what we build inside it

### 8a. Data (entities)
- **Brand:** name, voice, rules (list), banned_phrases, must_say, colors, logo_url
- **Brief:** brand_id, product, target_audience, channel, goal, video_url, status, source (oasis / app)
- **Section:** brief_id, name, kind (core / nearby / outsider), seats, description
- **Persona:** brief_id, section_id, seat, card (JSON)
- **Variant:** brief_id, cut_number, video_url, parent_variant_id, status (draft / checked / fixed / approved / rejected)
- **Check:** variant_id, kind (brand_guard / abcd), pass, items (list of {rule, result, reason, timestamp, fix})
- **Rating:** variant_id, persona_id, swipe_2s, watch_end, send, act, quote
- **ArenaResult:** variant_id, swipe_pct, watch_pct, send_pct, act_pct, by_section (JSON), top_reasons
- **EditPlan:** variant_id, steps (list), status, output_variant_id
- **Approval:** variant_id, approver, decision (yes / no / change), note, created_at, source (oasis / fallback)
- **TrackedLink:** variant_id, slug, dest_url, qr_url
- **Click / RoomVote:** link_id or variant_id, created_at, user_agent, bot_guess

### 8b. Backend functions
| Function | What it does |
|---|---|
| `readOasisBriefs` | Polls the Oasis room. A new brief starts a run |
| `brandGuard` | Video text + speech + brand rules → breaks with fixes |
| `abcdCheck` | Video → Gemini with the ABCD questions → yes/no, reasons, timestamps |
| `buildCrowd` | Brief + audience data → sections (60/25/15) → 1,000 persona cards |
| `runArena` | 20 parallel AI calls x 50 cards → Ratings + ArenaResult |
| `planFix` | Checks + crowd scores + Gemini timestamps → EditPlan |
| `autoFix` | EditPlan → VEED (or ffmpeg.wasm) → new Variant → `runArena` again |
| `sendToOasis` / `pollApproval` | Post the card, read the YES/NO/Change |
| `go` | Tracked link: save a Click with a bot guess, then redirect |
| `vote` | Room QR page: save a RoomVote, light a gold seat |

**Keys:** put the Gemini key, the VEED key and the Oasis key in **Base44 secrets.** Make the AI calls from backend functions with our own Gemini key, so that the Base44 credits do not run out.

### 8c. Bad inputs (the judges check this)
- No video, or a file that is too long (more than 60 s) → a clear message: "Upload a video of 60 seconds or less."
- No brand rules → use a default rule set and show a warning.
- AI call fails → retry once, then show "Crowd unavailable, try again."
- The Oasis API is down → switch to the in-app YES button and show it clearly.

### 8d. Base44 prompts (send them in order, one feature each)
1. *"Build 'Brand Guard Arena' for the one marketer at a small brand who makes video ads with AI. Create these entities: [paste 8a]. Screens: Brand Kit, New Brief (upload video + target audience), Checks, Arena, Fix, Approvals, Proof. Dark background, one lime accent, large type, no gradients. Build only the screens and entities now."*
2. *"Add the backend function brandGuard: send the video to Gemini (our key from secrets) with the Brand's rules, banned_phrases and must_say. Return the breaks as {rule, quote, timestamp, fix}. Save a Check of kind brand_guard. Show a green or red badge and each break on the Checks screen."*
3. *"Add the backend function abcdCheck: send the video to Gemini with this list of ABCD questions [paste section 3, step 3]. For each, return yes or no, a reason and a timestamp. Save a Check of kind abcd. Show the A, B, C and D groups with green and red items."*
4. *"Add buildCrowd: from the Brief's target_audience, create Sections: 60% core, 25% nearby, 15% skeptics, 1,000 seats in total. Create one short factual Persona card for each seat (fields: [paste 4c]). Then add runArena: split the 1,000 cards into 20 groups of 50 and call Gemini for all 20 in parallel. Each seat returns swipe_2s, watch_end, send, act and a quote. Save the Ratings and an ArenaResult."*
5. *"Add the Arena screen: a full-screen three.js night stadium built from code shapes (no model files): a bowl with tiered seats, 1,000 instanced people, 4 floodlights, a big screen that plays the variant video, a green pitch and fog. Color each person from their Rating: green, grey or red. Group the seats into labeled sections. Float short quotes above 8 random seats. Show a score panel: % swipe, % watch to end, % send, % act."*
6. *"Add planFix and autoFix: from the failed checks and low scores, ask Gemini for the timestamps of the strongest moment, the dead seconds and where the brand appears. Make an EditPlan with up to 3 steps: move the strongest moment to 0:00, put the logo at 0:01, add captions. Call the VEED API (our key from secrets) to make the new video. Save it as a new Variant, run runArena on it, and show the old and the new stadium side by side."*
7. *"Add sendToOasis and pollApproval: post the variant card to our Oasis room [card text from 7c]. Poll every 5 seconds. On YES, save an Approval and create a TrackedLink with a QR code. On NO, save the reason. On 'Change it', send the note to planFix and run again."*
8. *"Add the public page /vote: it shows ad A and ad B, and the visitor taps the one they would watch. Save a RoomVote. On the Arena, add a section called 'This room' and light one gold seat for each vote, live. Show 'AI crowd predicted: X. This room picked: Y.'"*

Plan for about 60 prompts or fewer. Use one feature per prompt.

---

## 9. Build plan by the hour (2 people)

| Time | Akhil | Mark | Check before moving on |
|---|---|---|---|
| **Now (before 10:30)** | Redeem the Base44 coupon. Pick the Sportacle reel (30 to 60 s, cricket AND tennis). Write the Sportacle brand rules | Redeem the **VEED API code** (first 80 only). Make the Oasis room and the API key. Get a Gemini key | Codes redeemed, keys ready |
| 10:30 to 11:00 | Prompt 1: app, entities, screens | Test one Oasis message from a Base44 function. Read the VEED docs: can it trim and overlay? | A message shows in the Oasis room |
| 11:00 to 12:00 | Prompts 2 and 3: Brand Guard + ABCD on the real reel | Prompt 4: buildCrowd + runArena | The real reel gets real breaks and real ratings |
| **12:00** | Use the agent's edit plan to make the fixed cut. **Post it on Sportacle's Instagram** | Prompt 7: the Oasis approval loop + the fallback | The post is live. One real YES flips the status |
| 12:00 to 1:30 | Prompt 5: the 3D Arena (eat while building) | Talk to 2 people in the room (customer interviews, section 12) | The seats color from real ratings |
| 1:30 to 2:30 | Prompt 6: autoFix with VEED | Prompt 8: the room vote page + gold seats. The `go` link | A new cut renders. A phone vote lights a seat |
| 2:30 to 3:00 | Polish: the old vs new stadium, the score panel, bad-input messages. **Save a pre-rendered fixed cut** | Talk to 3 more people. Write the LinkedIn post draft | Works on a phone and a laptop |
| 3:00 to 3:20 | Full run 3 times together | Same | Works 3 times in a row |
| **3:20 to 3:40** | **Freeze the code.** Record the Loom (2 to 3 min) | Publish the Base44 app. Read the Instagram numbers | Loom link + app link |
| **3:40 to 4:00** | Submit on the form (section 13) | Post on LinkedIn with all 5 tags | **Submitted before 4:00** |
| 4:15 / 5:30 | Judging / the top 5 live demo | Run the QR and the Oasis phone during the demo | |

**Must have (the demo fails without these):** Brand Guard, the stadium with the target-based crowd, the Oasis YES, the room QR with gold seats, the 12:00 Instagram post.
**Nice to have:** the live VEED render (the saved backup covers it), 3 stadiums for 3 audiences, the Niche Playbook.

---

## 10. The 3-minute demo script

1. **(0:00 to 0:20) Problem.** "Brands can now make endless ads but can't tell which ones work. Since Oct 30, ChatGPT Ads rewrites your ad by default, and you can't preview each version. Small brands have nobody to say no."
2. **(0:20 to 0:35) Brief.** Show the brief in the Oasis room: "Holiday reel for Sportacle, Gen Z cricket fans in India." "Sportacle is our own game: cricket and tennis you play with your body through a webcam, 89,000 players. It is customer zero."
3. **(0:35 to 1:00) Checks.** Brand Guard: "'best cricket game' breaks our rule 'say cricket AND tennis.'" ABCD: "No brand in the first 5 seconds, no captions."
4. **(1:00 to 1:30) Arena.** The stadium fills with 1,000 viewers built from the target audience. Seats turn red. "62% would swipe in 2 seconds. The skeptics section hates it."
5. **(1:30 to 2:00) autoFix.** "The agent moves the six to the first second, puts the brand at 0:01 and adds captions." The new cut plays. The stadium turns green.
6. **(2:00 to 2:20) A judge steers from Oasis.** Hand a judge the phone with the Oasis room. The card is there. "You're the brand manager. Type 'Change it' and tell it what you want." They type "make the hook funnier". The room replies at once: "On it." Earlier taste note on screen: "Saved: too salesy." "Every NO teaches it your brand's taste."
   - While the new cut renders, go to step 7 (the QR). Come back when the new card lands, and the judge taps **YES**. "The AI crowd predicts. The human decides."
   - **Backup:** if the live change is slow, show the YES on the existing card and show the new cut when it arrives during Q&A.
7. **(2:20 to 2:45) Proof.** "Scan this QR now. You are section 7." Gold seats light up live. "The crowd predicted ad B. This room picked ad B." Then the real Instagram post: "We posted this at noon. Here are its real numbers."
8. **(2:45 to 3:00) Business.** "Small brands and creators pay monthly for a creative team that tests and fixes ads before they spend. We start with Sportacle. Real people decide."

If the room picks the other ad: *"That is why real people check the AI. The crowd learns from this."*

---

## 11. The business (Business Execution = 25%)

- **Customer:** the founder or single marketer of a small brand (1 to 20 people), and creators who run paid reels.
- **First customer:** Sportacle (our game, 89,000 players). It has real brand rules, real reels and real ad spend.
- **What they pay for:** fewer wasted ad dollars and no off-brand ads.
- **Price (a hypothesis, test it in the interviews):** a monthly plan, for example about $99/month for small brands, more for agencies. Do not state a price as a fact.
- **Why now:**
  - AI makes ads faster than anyone can check them.
  - The platforms now change ads with no approval.
  - Agents will buy media next year, and every agent needs a human YES before money moves.
- **Moat:**
  - each brand's taste data (every YES and NO);
  - the real-click calibration of the crowd;
  - later, our own watch-time model trained on real retention data.
- **Competitors:**
  - Okara (an "AI CMO," $99/mo);
  - Creatify and Arcads (they make ads, they do not check them);
  - Artificial Societies (simulated audiences for LinkedIn posts, not ads);
  - Neurons (attention heatmaps; prices are not public);
  - other creative scorers (they score, but they do not fix or prove).
- **Our difference:** the full loop: check, test on your audience, fix, human YES, real proof.

---

## 12. Customer interviews (ask 5 people in the room)

1. "How do you choose which ad to run today? How many do you make for each one you run?"
2. "Did an AI tool ever make an ad that was off-brand? What happened?"
3. "How much do you spend to learn that an ad does not work?"
4. "Would you trust a test on 1,000 AI viewers if real clicks checked it?"
5. "What would you pay each month for this? Who in your team would approve it?"

Write down one exact quote and one price. Use the best quote in the pitch.

---

## 13. Submission text (drafts; edit before you submit)

**Project name:** Brand Guard Arena
**Track:** The Creative Department
**Also enter:** Best use of Oasis, Best use of VEED, Best Content

**Description (about 150 words):**
> Brands can now make endless AI ads but can't tell which ones work. Brand Guard Arena is an AI creative team for small brands. A marketer posts a brief and a video in their Oasis team room. The agents check the video against the brand's rules and against Google's ABCD rules for effective ads. Then they test it on a 3D stadium of 1,000 AI viewers built from the brand's target audience. Each viewer says if they would swipe, watch to the end, send it to a friend or act. When the crowd says no, the agent edits the video itself with VEED and runs the test again until the stadium turns green. A human approves the final cut in Oasis, and real clicks prove the result. We built it for Sportacle, our own cricket and tennis webcam game with 89,000 players, and we tested it today on a real reel and a real Instagram post.

**How we use Base44 and Oasis:**
> Base44 is the whole product: the data (brands, briefs, personas, ratings, edits, approvals, clicks), the backend functions (brand check, ABCD check, crowd build, parallel crowd ratings, edit planning, VEED edits, tracked links), the 3D stadium and the public vote page. Oasis is where the team works with the agents: the brief starts in the Oasis room, the Creative Director agent posts each finished cut as an approval card, a human taps YES, NO or Change it, and the results come back to the room. Nothing goes live without a human YES in Oasis.

**Customer and money:** Small brands and creators who make video ads with AI. A monthly subscription. Sportacle is customer zero.

**SDKs:** Base44, Oasis, VEED.

### LinkedIn post draft (Best Content; edit in your own voice)
> Today at the Madison Avenue hackathon we built Brand Guard Arena: an AI creative team that checks your ad against your brand rules, tests it on a 3D stadium of 1,000 AI viewers built from your real audience, fixes the video until the crowd turns green, and waits for a human YES in Oasis. We tested it on a real reel for Sportacle (cricket and tennis you play with your webcam) and posted the fixed cut live at noon. [demo clip]
> Built on @Base44 + Oasis + VEED. Thanks @Plug and Play @localhost:nyc @Somya Gupta @Olivia Iarmak

**Tag all 5:** Plug and Play, Base44, localhost:nyc, Somya Gupta, Olivia Iarmak. The post must be live by 4:00 PM.

---

## 14. What to say and what NOT to say

**Say:**
- "A screen, not a predictor. Real people decide."
- "The AI crowd predicts. The human decides. Real people prove it."
- "Ads that follow Google's ABCDs showed a **predicted** 30% lift in a Kantar study."
- "89,000 players."
- "Cricket and tennis."

**Do NOT say:**
- "It predicts what goes viral." / "It knows your audience." / "We read minds."
- Any accuracy number for our crowd. We have none until the clicks come in.
- "30% more sales" (it was a prediction).
- "1,000 independent agents." Say "1,000 viewers built from your audience."
- "All organic." Say "89,000 players."
- "Cricket game" alone.
- Anything bad about another team's project.

---

## 15. Questions judges may ask (with answers)

| Question | Answer |
|---|---|
| "How accurate is the AI crowd?" | "We do not claim accuracy. Research shows AI crowds make people too alike. That is why we build the crowd from real audience data, use more than one model, and let real clicks set the weights. Today the room checked it live." |
| "Isn't this just another ad scorer?" | "A score stops at 'this is bad.' We fix the video, test the fix on your audience, get a human YES and prove it with real clicks." |
| "Why Oasis?" | "Ads need a human YES before money moves. Oasis is where the team and the agents work together. The brief starts there, the team steers the ad there ('Change it: funnier hook'), the brand's taste lives there, and the YES happens there." |
| "What if someone types nonsense in 'Change it'?" | "The agent only makes edits it can do well today: the hook, the order, the logo and captions. Anything else, it says so in the room. And the new cut still has to pass Brand Guard and the crowd." |
| "Why would a small brand pay?" | "One bad ad wastes more than a month of the plan. And today no one checks the AI's ads before they go out." |
| "What is the data moat?" | "Every NO and Change note becomes the brand's taste memory, and the next cut follows it. You saw it live: 'too salesy' went in, and the next cut dropped the hype. Every real click calibrates the crowd. Later we train our own watch-time model on real retention data." |
| "Did you use a brain model?" | "We looked at Meta's TRIBE v2. It is non-commercial, and a 2026 study found its brain signal did not match YouTube's 'most replayed' data. So we chose rules we can check and real clicks." |

---

## 16. Risks and what to do

| Risk | What to do |
|---|---|
| Base44 cannot render the 3D scene | Host only the stadium view as a static page and embed it. All data and logic stay in Base44. Tell the judges |
| GLB models do not load in Base44 | Build the stadium from code shapes (already the plan) |
| The VEED code is gone (first 80) | Use ffmpeg.wasm in the browser, or the saved pre-rendered cut |
| VEED cannot trim or reorder | VEED does captions and reframing; ffmpeg.wasm does the cut and reorder |
| The Oasis approval card does not work | Normal message + a "YES" reply that Base44 reads. Tell the judges |
| The AI crowd is slow | Use fewer seats (500) or a faster model. Cache the result of the demo run |
| The room picks a different ad than the crowd | Say: "That is why real people check the AI." It makes the point stronger |
| The Instagram post gets few views by 3:30 | Show what we have, honestly. "Real data, early numbers." |
| We run late | Cut the nice-to-haves at 2:30. Freeze the code at 3:20 no matter what |
| Base44 credits run out | Make the AI calls from backend functions with our own Gemini key |

---

## 17. Later (after today)

1. **Niche Playbook:** the AI watches about 1,000 cricket and tennis reels, compares the hits with the flops (rank by views compared with the account's normal views, not raw views), and learns what wins in our niche. About $4 of Gemini for 1,000 reels. Use only legal data sources (our own reels, the Meta Ad Library, TikTok Creative Center).
2. **Back-test:** run the crowd and ABCD on all 40 Sportacle reels and compare with their real numbers.
3. **Our own watch-time model:** train it on real retention data, the way the SnapUGC research did. We can sell it.
4. **Our own edit server:** FFmpeg on a small server, cheaper than an API at scale.

---

## 18. Sources (the main ones)
- Event site (rules, judging, schedule, resources): localhost-nyc.com hackathon page, read Dec 11.
- Google ABCDs Detector (Apache-2.0): https://github.com/google-marketing-solutions/abcds-detector
- YouTube ABCDs + the Kantar study: https://www.youtube.com/intl/en_ae/ads/abcds-of-effective-video-ads
- X ranking weights (open code): https://github.com/xai-org/x-algorithm
- Mosseri on watch time, likes and sends: https://www.socialmediatoday.com/news/instagram-shares-algorithm-2025/738034/
- AI crowd problems: https://arxiv.org/abs/2608.14606 and https://arxiv.org/abs/2607.26348
- TRIBE brain signal vs YouTube "most replayed": https://arxiv.org/abs/2607.01400
- ChatGPT Ads creative enhancements on by default: https://help.openai.com/en/articles/20001614
- VEED API docs: https://api.veed.io/docs
- Oasis docs: https://joinoasis.com/docs/overview
- Full research: `research/viral-models-skills-2026-12-11/REPORT.md`, `research/madison-ave-hackathon-2026-12-10/EVENT-PAGE-RULES-2026-12-11.md`
