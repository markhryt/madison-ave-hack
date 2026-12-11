# Base44 kickoff: facts, memory, first prompt, and the split (Akhil + Mark)

**Read with:** `Brand-Guard-Arena-FINAL.md` (what we build and why). This file is **how** we build it in Base44.
**Time check:** it is about 12:00. The deadline is 4:00 PM. We have about 4 hours, so this file cuts the scope to the must-haves.

---

## 1. What Base44 can do (checked in docs.base44.com today)

| Topic | Fact | What it means for us |
|---|---|---|
| **Plan** | Builder plan = **250 message credits** + **10,000 integration credits** a month | Enough. Do not waste message credits on vague prompts |
| **Message credits** | Each build prompt uses them. Discuss mode uses about 0.3 for each message. "Fix for free" on an error is free on paid plans. Manual style edits in Select mode are free | Use **Discuss** to ask questions. Click **Fix for free** on errors. Do not type "fix it" |
| **Built-in AI** | `InvokeLLM` costs about 1 integration credit a call on the automatic model. Models you can name: `automatic`, `gemini_3_8_flash`, `gpt_6_luna`, `claude-sonnet-5` and stronger ones (they cost more). It takes `response_json_schema` and `file_urls` | **We need no Gemini key.** 20 crowd calls = about 20 credits |
| **Video as AI input** | The docs say `file_urls` takes "files (including images)." **Video is not confirmed** | Test it first (step 5). Fallback: the browser takes 1 frame a second + `TranscribeAudio` (audio up to 25 MB) |
| **Backend functions** | Deno. `import { createClientFromRequest } from "npm:@base44/sdk"`. Limits: **5 minutes**, **128 MB memory**, 10,000 outgoing requests a call. Each function has a public URL: `https://<app>.base44.app/functions/<name>`. With no logged-in user, use `asServiceRole`. 100 runs = about 1 credit. A chain of functions that call each other can be 7 long at most | Good for parallel AI calls, Oasis and VEED. Do not load big videos into memory. Do not chain functions; call each one from the frontend |
| **Secrets** | App secrets hold API keys, and backend functions read them | The Oasis key and the VEED key go there. Never paste a key into a prompt |
| **Other built-ins** | `UploadPublicFile` (about 1 credit), `GenerateImage`, `GenerateVideo` (about 5 credits for each second), `TranscribeAudio`, `SendEmail` | Upload the reel with UploadPublicFile |
| **npm packages** | Ask in the chat: "add the npm package X" | `three`, `qrcode`, and `@ffmpeg/ffmpeg` if we need it |
| **3D** | The docs say you can build "3D games built with three.js" | The stadium is OK. GLB loading is not confirmed, so we use code shapes |
| **Public pages** | App Visibility can be **Public (no login)**. Data with no permission rule is then open to all | We need this for the `/vote` QR page. Only RoomVote may be created by the public |
| **Realtime** | "Actors" (WebSocket rooms) exist, but they take time to learn | We **poll** every 2 to 3 seconds |
| **Custom Instructions** | More options (bottom right of the AI chat) → **Custom Instructions**. The AI follows them on every prompt. Main only | **This is the app's memory** (section 3) |
| **Freeze Files** | More options → Freeze Files. The AI cannot edit frozen files | Freeze each part when it works |
| **File library** | Holds PRDs, images and videos (video up to 100 MB). Attach a file to a prompt as context | Upload `Brand-Guard-Arena-FINAL.md` and the reel |
| **Plan mode** | On the home screen, before the first build. It costs a fraction of a credit, and it makes a plan you can edit. If the prompt is detailed, it goes straight to the plan | Use it for the kickoff prompt |
| **Version history** | You can restore any earlier version | If a prompt breaks the app, **revert**. Do not argue with the AI |
| **Branches** | Each branch has its own chat, preview, pages and design. **Data and entities are shared and live on every branch.** "Merge to main," then publish | This is how we split the work (section 6) |
| **Multiplayer** | Two people can build in one app, and the prompts go into one queue | Backup way to share, but the builds run one by one |
| **Publish** | The Publish button gives a public `base44.app` link | The submission needs this link |

**Not confirmed (test, do not assume):** video in `file_urls`; GLB models; the size limit of Custom Instructions; if Custom Instructions apply inside a branch (so each branch chat starts with the short context in section 6).

### 10 rules for prompts (from Base44's own guide)
1. One feature for each prompt. Wait for the build to finish.
2. Describe the screen, not the idea: what is on it and where.
3. Say why you want it.
4. For a change: **where** + **what** + **what to leave alone** ("Do not change any other page").
5. Use Discuss mode for questions (about 0.3 credits).
6. Paste a screenshot when something looks wrong.
7. Click "Fix for free" on errors.
8. Revert a bad build at once.
9. Freeze files that work.
10. Never paste secrets into the chat.

---

## 2. Setup (10 minutes, before the first prompt)

1. **Akhil:** redeem the Base44 coupon (Builder plan). Pick the model: keep **Auto** (a manual model can cost more).
2. **Akhil:** invite Mark as a **collaborator** on the app, right after the app exists (step 4).
3. **Mark:** redeem the VEED API code. Make the Oasis room and the Oasis API key.
4. Both: have the Sportacle reel (MP4, 30 to 60 s, cricket and tennis, **under 25 MB**) and the logo ready.

---

## 3. The memory: paste this into Custom Instructions

After the first build: AI chat → More options → **Custom Instructions** → paste:

```text
PROJECT: Brand Guard Arena. Hackathon app, deadline today 4 PM. Working demo beats polish.
WHAT IT IS: An AI creative team for small brands. A marketer gives a brief and a video ad. The app (1) checks the ad against brand rules and Google's ABCD ad rules, (2) tests it on a 3D stadium of 1,000 AI viewers built from the target audience, (3) plans and makes video fixes, (4) gets a human YES in an Oasis room, (5) proves it with real votes and clicks.
RULES FOR EVERY BUILD:
- Change only what the prompt asks. Never rename or delete entities, fields, pages or functions.
- Entities are final. Do not change schemas unless the prompt says so.
- All AI calls go through backend functions with InvokeLLM and a response_json_schema. Default model: automatic.
- API keys only from app secrets: OASIS_API_KEY, OASIS_ROOM_ID, VEED_API_KEY. Never hard-code keys.
- Backend functions use asServiceRole and return { ok, data, error }. On failure return a clear error message. The UI shows it in plain words.
- Do not call one backend function from another. The frontend calls each step.
- The frontend polls for updates every 3 seconds. No websockets.
- 3D uses three.js with code-made shapes and InstancedMesh only. No GLB or model files.
- Design: near-black background (#0a0d0a), one lime accent (#b6ff3c), white text, large type, no gradients, no purple. Font: Outfit.
- Brand copy rules: say "cricket and tennis" (never cricket alone), "89,000 players". No em dashes.
- Keep every page working on a phone.
```

Also upload `Brand-Guard-Arena-FINAL.md` to the **file library**, and attach it to the kickoff prompt.

---

## 4. Prompt 0: the kickoff (Akhil, in Plan mode, with the FINAL file attached)

**Goal of this prompt:** the full context + an empty skeleton. No features yet.

```text
Build the skeleton of "Brand Guard Arena". Build ONLY the skeleton now: entities, empty pages, navigation and stub backend functions. I will add each feature in later prompts, one at a time.

WHO IT IS FOR: the one marketer at a small brand who makes video ads with AI and cannot tell which ad works or if it breaks brand rules.

THE FLOW (for context, do not build the logic yet):
1. Brief: the user enters a target audience and uploads a video ad.
2. Checks: Brand Guard (brand rules) and ABCD Coach (Google's ABCD ad rules) list problems with fixes.
3. Arena: a 3D stadium of 1,000 AI viewers, built from the target audience, rates the ad. Seats glow green, grey or red.
4. Fix: the AI makes an edit plan and a new cut. The stadium tests the new cut.
5. Approval: a human says YES, NO or Change it in an Oasis team room.
6. Proof: a public vote page with a QR code. Each real vote lights a gold seat.

ENTITIES (create exactly these, these names and fields are final):
- Brand: name, voice, rules (array of strings), banned_phrases (array), must_say (array), logo_url
- Brief: brand_id, product, target_audience, channel, goal, video_url, status (draft/running/done), source (app/oasis)
- Section: brief_id, name, kind (core/nearby/outsider), seats (number), description
- Persona: brief_id, section_id, seat (number), card (object)
- Variant: brief_id, cut_number, video_url, parent_variant_id, status (draft/checked/fixed/approved/rejected)
- Check: variant_id, kind (brand_guard/abcd), pass (boolean), items (array of objects: rule, result, reason, timestamp, fix)
- Rating: variant_id, persona_id, section_id, seat, swipe_2s (boolean), watch_end (boolean), send (boolean), act (boolean), quote
- ArenaResult: variant_id, swipe_pct, watch_pct, send_pct, act_pct, by_section (object), top_reasons (array)
- EditPlan: variant_id, steps (array of objects), status, output_variant_id
- Approval: variant_id, approver, decision (yes/no/change), note, source (oasis/app)
- RoomVote: brief_id, variant_id, voter_id
- Click: variant_id, user_agent, bot_guess (boolean)

PAGES (create each with a title and a one-line placeholder, plus a left sidebar):
- Brand Kit, New Brief, Checks, Arena, Fix, Approvals, Proof
- Vote (a public page at /vote with no sidebar and no login)

BACKEND FUNCTIONS (create each as a stub that returns { ok: true, data: null, todo: true }):
checkAd, buildCrowd, runArena, planFix, autoFix, sendToOasis, pollApproval, vote, go

SEED DATA: one Brand named "Sportacle" with voice "playful, direct, young", rules ["Always say cricket and tennis, never cricket alone", "Say 89,000 players, never visitors", "Never say: No app, no install", "No em dashes"], banned_phrases ["No app, no install", "best cricket game"], must_say ["cricket and tennis"].

DESIGN: near-black background #0a0d0a, one lime accent #b6ff3c, white text, the Outfit font, large type, no gradients, no purple. It must work on a phone.

Do not build any feature logic, AI call or 3D scene yet.
```

**After the build:**
1. Check: 8 pages open, 12 entities exist, the Sportacle brand exists.
2. Paste the Custom Instructions (section 3).
3. Set App Visibility to **Public (no login)**. In data permissions, let the public **create** RoomVote and Click only, and **read** Variant and Brief.
4. Add the secrets: `OASIS_API_KEY`, `OASIS_ROOM_ID`, `VEED_API_KEY`.
5. Invite Mark. Each person makes one branch (section 6).

---

## 5. The 2-minute video test (Mark, right after the skeleton)

In **Discuss mode**, ask:
```text
Can InvokeLLM read a video file through file_urls with the model gemini_3_8_flash? If yes, what is the size limit? Answer only, do not build.
```
Then test it for real inside `checkAd` (Mark's prompt M1).
- **If video works:** use the video URL.
- **If not:** use the fallback in M1: the browser takes 1 frame each second from the video (a canvas), uploads the frames, and sends the frames plus the `TranscribeAudio` text to the AI. The frame number gives the timestamp.

---

## 6. The split: two branches, two halves

**The rule that stops conflicts:**
- **Akhil = what people see** (pages, components, the 3D stadium). Branch: `akhil-ui`.
- **Mark = what runs behind** (backend functions, Oasis, VEED, the AI calls). Branch: `mark-backend`.
- **Nobody changes an entity.** Entities are shared and live on every branch. If a field is missing, tell the other person first.
- Akhil does not edit functions. Mark does not edit pages (except small test buttons on the **Approvals** page).

**The contract between the halves** (the function names and what they return):

| Function | Input | It writes | Returns |
|---|---|---|---|
| `checkAd` | variant_id | 2 Check records | `{ok, data:{brand_guard, abcd}}` |
| `buildCrowd` | brief_id | Sections + 1,000 Personas | `{ok, data:{sections}}` |
| `runArena` | variant_id | Ratings (in groups of 50) + ArenaResult | `{ok, data:{arena_result_id}}` |
| `planFix` | variant_id, note (optional, from "Change it") | EditPlan | `{ok, data:{edit_plan_id, steps}}` or `{ok:false, error:"cannot_do", message}` |
| `autoFix` | edit_plan_id | a new Variant | `{ok, data:{variant_id}}` |
| `sendToOasis` | variant_id, kind (card / status / taste), text (for status and taste) | (posts to the room) | `{ok}` |
| `pollApproval` | variant_id | Approval | `{ok, data:{decision, note}}` |
| `vote` | brief_id, variant_id, voter_id | RoomVote | `{ok}` |

Akhil builds the UI against these names. Until Mark's function is ready, Akhil uses a **"Load demo data"** button that writes fake Ratings, so the stadium work does not wait.

**Start each branch chat with this line** (Custom Instructions may not apply on a branch):
```text
Context: this is Brand Guard Arena. Follow the app's custom instructions: change only what I ask, never change entities, AI calls only in backend functions with InvokeLLM + JSON schema, keys only from secrets, dark + lime design, three.js with code shapes only.
```

### Akhil's prompts (branch `akhil-ui`)

**A1. New Brief + Checks pages (20 min)**
```text
On the New Brief page, build a form: brand (select, default Sportacle), product, target audience (text, with the example "Gen Z cricket fans in India"), channel (Instagram/TikTok/YouTube Shorts), and a video upload (UploadPublicFile, MP4 only, max 60 seconds and 25 MB, with a clear error if larger). On submit, create a Brief and a Variant (cut_number 1), then call the backend functions checkAd and buildCrowd, show progress, and go to the Checks page. On the Checks page, show the video and two columns from the Check records: Brand Guard and ABCD Coach (grouped A, B, C, D). Each item shows a green or red dot, the reason, the timestamp and the fix. Add a button "Run the Arena" that opens the Arena page. Do not change any backend function.
```

**A2. The 3D Arena (60 min, the most important screen)**
```text
Build the Arena page as a full-screen three.js scene (add the npm package three). No model files, code shapes only. A night stadium: an oval bowl with 12 tiered rows, 1,000 seats, each seat one low-poly person (a capsule body and a sphere head) drawn with InstancedMesh, 4 floodlight towers, a green pitch, light fog, a dark sky, and a big screen at one end that plays the Variant video as a texture. Slow automatic camera orbit, and drag to rotate. Split the seats into blocks by Section and show a floating label over each block with the section name. Color each seat from its Rating: green if act or send is true, red if swipe_2s is true, grey otherwise, dark if there is no Rating yet. Poll the Rating records every 3 seconds so the seats light up as the ratings arrive. Float the quote of 8 random rated seats above them, and change them every 4 seconds. On the right, a panel shows from ArenaResult: % swipe in 2 s, % watch to end, % send, % act, a bar for each section, and the top 3 reasons. Add a button "Run the crowd" that calls runArena, and a small button "Load demo data" that creates random Ratings for testing. Do not change any other page.
```

**A3. Fix page: old vs new (30 min)**
```text
Build the Fix page. Show the EditPlan steps as a clear numbered list (for example "Move 0:07 to 0:00", "Logo at 0:01", "Captions on"). A button "Plan the fix" calls planFix. A button "Make the new cut" calls autoFix, with a progress state. When the new Variant exists, show the old and the new video side by side with their four scores, and a button "Test the new cut in the Arena" that opens the Arena for the new Variant. Do not change any other page.
```

**A4. Vote page + gold seats (30 min)**
```text
Build the public /vote page for phones, with no login: it reads brief_id from the URL, shows the original cut and the fixed cut as two large cards with their videos, and asks "Which one would you watch?". One tap calls the vote function with a random voter_id saved on the device, then shows "Thanks, look at the big screen". One vote for each device. On the Proof page, show a large QR code (npm package qrcode) for the /vote link, the live vote count for each cut, and the line "AI crowd predicted: X. This room picked: Y." On the Arena page, add one more block of seats named "This room" and turn one seat gold for each RoomVote, polling every 2 seconds. Do not change any other page.
```

### Mark's prompts (branch `mark-backend`)

**M1. checkAd (30 min)**
```text
Implement the backend function checkAd(variant_id). Load the Variant, its Brief and the Brand. Call InvokeLLM (model gemini_3_8_flash, file_urls = [the video URL], with a response_json_schema) two times in parallel. Call 1, Brand Guard: find every place where the spoken words or the on-screen text break the Brand's rules, banned_phrases or must_say; return items {rule, result: "fail", reason, timestamp, fix}. Call 2, ABCD Coach: answer these checks with pass or fail, a reason, a timestamp and a fix: Attention (story arc with rises and falls, has sound, on-screen text, tight framing, human voice, talks to camera); Branding (brand shown in the first 5 seconds, brand said out loud, product close-up); Connection (people on screen, casual language, humor, product in real use); Direction (call to action as text, call to action spoken); Format (vertical 9:16, made for short form). Also return strongest_moment_seconds and dead_seconds (array of ranges). Save two Check records (kind brand_guard and abcd) and set the Variant status to checked. If the model cannot read the video, return { ok: false, error: "video_not_supported" }. Use asServiceRole. Do not change any page or entity.
```
If the result is `video_not_supported`, send this:
```text
Change checkAd to accept frame_urls (array of image URLs, one frame per second, in order) and transcript (text) instead of reading the video. Tell the model that frame N is second N. On the New Brief page only, after the upload, take one frame each second from the video with a hidden canvas (max 60 frames, 480 px wide), upload them with UploadPublicFile, run TranscribeAudio on the video's audio, and pass both to checkAd.
```

**M2. buildCrowd + runArena (45 min)**
```text
Implement buildCrowd(brief_id). With one InvokeLLM call (JSON schema), turn the Brief's target_audience into 4 to 6 Sections: 60% of 1,000 seats for the core target, 25% for 1 or 2 nearby audiences, 15% for "Skeptics" who dislike ads. Each Section has a name, kind, seats and a one-line description. Then create the 1,000 Persona records in code, without an LLM: for each seat pick random values that fit its section for age, country, phone, main_app, scroll_speed (fast/medium/slow), trust_in_ads (low/medium/high), mood and time_of_day, and save them in card. Use bulk create.

Implement runArena(variant_id). Load the 1,000 Personas and the two Check records. Split the personas into 20 groups of 50. For all 20 groups in parallel, call InvokeLLM (model automatic, JSON schema) with: the ad description from the checks (what happens each second, the words, the problems found), and the 50 persona cards. Ask it to answer for each persona as that person, honestly and not politely: swipe_2s, watch_end, send, act (booleans) and a quote of at most 12 words in that person's voice. Skeptics are hard to please. Save each group's Ratings with bulk create as soon as that group returns. Retry a failed group one time. At the end, save an ArenaResult with the four percentages, the same four for each section in by_section, and the top 3 reasons from one more InvokeLLM call over 40 sample quotes. Use asServiceRole. Do not change any page or entity.
```

**M3. Oasis (40 min; the rule says Oasis is core)**
```text
Implement sendToOasis(variant_id) and pollApproval(variant_id). Use the secrets OASIS_API_KEY and OASIS_ROOM_ID. sendToOasis sends POST https://api.joinoasis.com/api/v1/rooms/{OASIS_ROOM_ID}/messages with the header X-API-Key and a message that says: the ad name and cut number, the Brand Guard result, the list of edits the AI made, the four crowd scores, and "Reply YES, NO or CHANGE + a note". pollApproval sends GET to the same messages URL, finds the newest human message after our card that starts with YES, NO or CHANGE, and saves an Approval (decision, note, approver name, source "oasis"); on YES it sets the Variant status to approved. On the Approvals page only, show each Variant with its card text, a "Send to Oasis" button, the live status (poll every 5 seconds) and a fallback "Approve here" button that saves an Approval with source "app". Log the raw Oasis response on an error so we can fix the field names.
```
The endpoints are confirmed in the docs (`research/05`). Check the exact message body fields at https://joinoasis.com/docs/api before sending. **Important:** the API key posts as the person who made it. `pollApproval` must skip our own card and any message from the key's owner, so in the demo the YES/CHANGE must come from Akhil's or a judge's account.

**M3b. "Change it" loop + taste memory (30 min, right after M3 works).** See plan 01, sections 7e and 7f.
```text
Extend the Oasis loop. Do not change any entity.
1) pollApproval: also accept messages that start with "Change it:" as decision "change". Save the text after the colon as the note. Ignore messages written by the API key owner.
2) sendToOasis: add an input kind. kind "card" (default) posts the full card as now. kind "status" posts the given text as a short message (for example "On it: making the hook funnier. New cut in about a minute."). kind "taste" posts "Saved to <brand name>'s taste: '<note>'. I'll follow this on every future cut."
3) On the Approvals page only: when a new Approval has decision "no" or "change" with a note, call sendToOasis with kind "taste". When the decision is "change", run this chain from the page, one call after another, showing each step: sendToOasis(kind "status") → planFix(variant_id, note) → autoFix(edit_plan_id) → runArena(new variant_id) → sendToOasis(new variant_id, kind "card"). If planFix returns error "cannot_do", post its message to the room with kind "status" and stop.
4) On the Brand Kit page only: add a "Brand taste" list that shows every Approval note with decision "no" or "change" for this brand, with who said it and when.
```
**Who replies in the demo:** a judge on Akhil's phone (Akhil's Oasis account), never Mark's account.

**M4. planFix + autoFix (40 min)**
```text
Implement planFix(variant_id, note optional): from the failed Check items, strongest_moment_seconds, dead_seconds and the ArenaResult, write an EditPlan with at most 3 steps, in this order of priority: (1) move the strongest moment to 0:00 if swipe_pct is over 40, (2) show the brand name and logo at 0:01 if "brand in first 5 seconds" failed, (3) add captions if "on-screen text" failed. Each step has type, from_seconds, to_seconds, text and reason. Allowed step types only: move_moment, hook_caption, logo, captions.
TASTE: load the 10 newest Approval notes with decision "no" or "change" for this Brand (Approval → Variant → Brief → Brand) and tell the model to follow them. Put the taste notes it followed in each step's reason.
NOTE (from "Change it"): if a note is given, it comes first. A note about the opening or the hook becomes a hook_caption step: a new opening line, at most 8 words, on screen at 0:00 to 0:02, in the Brand's voice, following must_say, banned_phrases and the taste notes. If the note asks for something none of the 4 step types can do, return { ok: false, error: "cannot_do", message: "I can change the hook, the order, the logo and captions today. Try one of those." }.
Also in checkAd: add the same taste notes to the Brand Guard call, and return any break as an item in the brand_guard Check with the rule written as "Taste: <note> (<decision> from <approver>, <time>)".
Implement autoFix(edit_plan_id): [fill in after reading the VEED API docs: which calls do captions, trim and overlay]. Save the output as a new Variant (cut_number + 1, parent_variant_id, status fixed) and copy the Checks with the fixed items marked as pass.
```
Read https://api.veed.io/docs first. The hook_caption step is the one the live "Change it" demo needs most: a text overlay at 0:00 to 0:02. **If VEED cannot render it in time,** autoFix creates the new Variant with the same video_url (no entity change: the hook text stays in the EditPlan whose output_variant_id is the new Variant), and the Arena and Fix pages read that EditPlan and show the hook text as an overlay on the player, labeled "preview". (A pre-rendered cut cannot work here, because the judge's note is live.) **If VEED cannot do the other edits in time:** make the fixed cut by hand once (any editor), upload it, and let `autoFix` attach that file as the new Variant. Tell the judges that the cut is pre-rendered. The edit plan itself is live and real.

**M5. vote + go (10 min)**
```text
Implement vote(brief_id, variant_id, voter_id): create one RoomVote; if this voter_id already voted for this brief, return { ok: false, error: "already_voted" }. Implement go as a public HTTP function: read variant_id from the query, save a Click with the user agent and bot_guess (true if the user agent looks like a bot or is empty), then redirect to https://livewebtennis.com.
```

---

## 7. Timeline (from 12:00)

| Time | Akhil (`akhil-ui`) | Mark (`mark-backend`) |
|---|---|---|
| 12:00 to 12:20 | Setup, **Prompt 0**, Custom Instructions, visibility, invite Mark | Codes, Oasis room + key, read the Oasis and VEED docs |
| 12:20 to 12:45 | A1 | Video test, M1 |
| 12:45 to 1:45 | **A2 (stadium)** with demo data | M2 |
| 1:45 to 2:15 | A3 | M3 |
| **2:15** | **Merge both branches to main. Run the real flow one time.** | Same |
| 2:15 to 2:50 | A4; the "preview" hook overlay on the player | M4, **M3b ("Change it" + taste)**, M5 |
| **2:50** | **Second merge. Publish.** Full run 3 times | Same. Fix only what blocks the demo |
| **3:20** | **Freeze.** Record the Loom | LinkedIn post (5 tags), submission text |
| **3:45** | **Submit.** | Check the links open in a private window |

**If we are late at 2:15, cut in this order:** live VEED render (use the pre-rendered cut) → `go` link → section bars → quotes. **Never cut:** the stadium, the Oasis YES, the vote QR. **Keep "Change it" from Oasis if at all possible** (it is the Oasis prize moment); if short on time, drop the Brand taste list on Brand Kit first, then the taste item in checkAd, and keep only "taste notes in the planFix prompt" + the "Saved to taste" room message.

**If a branch merge fails:** do not fight it. Both people work on main, and the prompts go into the shared queue.

---

## 8. Checks before we publish
- A private browser window opens the app and `/vote` with no login.
- A bad upload (too long, wrong type) shows a clear message.
- A full run works 3 times in a row.
- The Oasis room shows our card, and a YES in the room flips the status.
- "Change it: make the hook funnier" from Akhil's account makes a new card in the room within about a minute, and the taste note shows on the Brand Kit page.
- A NO with "too salesy" changes the next cut, and the card says so.
- No key appears in any prompt or page.
