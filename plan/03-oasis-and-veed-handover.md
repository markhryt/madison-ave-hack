# Oasis and VEED: what each one does in Brand Guard Arena, and what is left (for Mark)

Written Dec 11 2026, about 3:05 PM. The app is live on Base44: https://brand-guard-arena.base44.app

## 1. Where the app is now (all on Base44 main)

| Part | State |
|---|---|
| Brief with up to 6 ads | Works |
| Brand Guard + ABCD Coach (grounded in real frames) | Works |
| Crowd of 1,000 from the target audience | Works. The AI scores each audience section, and code draws the 1,000 viewers from those scores |
| 3D hall: cute pods, 4 agent bots, video wall with up to 6 ads, ratings strip | Works |
| Fix editor (edit list, smart player, timeline, text) + Director (type or voice) | Works. Test: swiped 77% to 46% |
| Oasis approval card + your "Change it" loop | Send works. The YES reply is not tested yet |
| VEED "make it vertical" | Built. Not tested: VEED_API_KEY is not in Secrets |
| Live ads (Meta CSV or Meta token, Watchdog, pause through Oasis) | Works with the real Meta export (23 ads) |
| Proof page + phone vote | Built. Needs one test with a phone |

## 2. Oasis: what it does in the product

Rule of the event: Oasis must be a core part of the product. Prize: Best use of Oasis ($500 + credits).

**The idea:** the AI does the work, and a human in the team's Oasis room keeps control. Nothing goes live and no ad stops without a human yes.

### 2a. What is built
| Function (Base44 backend) | What it does |
|---|---|
| `sendToOasis({ variant_id })` | Posts the approval card to the room: brand, cut, Brand Guard result, the edits the AI made, the four crowd numbers, the video link, and "Reply YES, NO or CHANGE + a note". Saves the message id and time on the Variant |
| `pollApproval({ variant_id })` | Reads the room. Finds the first human message after our card that starts with YES, NO or CHANGE. Saves an Approval. YES sets the Variant to approved. Your loop: CHANGE sends the note to the Director, which makes a new cut, tests it and posts a new card |
| `requestPause({ ad_stat_id })` / `pollPause(...)` | Live page: asks the room before it pauses a real ad. YES pauses it (through the Meta API when a token with ads_management exists; else it marks "Approved. Pause it in the ads manager.") |

### 2b. The API calls (verified in the Oasis docs, docs.joinoasis.com/api.md)
- Base URL: `https://api.joinoasis.com/api/v1`
- Header: `X-API-Key: <OASIS_API_KEY>`
- Send: `POST /rooms/{room_id}/messages` with `{ "content": "...", "idempotency_key": "...", "mentions": ["<agent uuid>"] }`
- Read: `GET /rooms/{room_id}/messages?limit=50` returns `{ messages: [ { id, sender_type, content, sent_at } ] }`
- There are no webhooks, so the app polls every 5 to 6 seconds.

### 2c. Secrets in Base44 (Dashboard, Secrets)
- `OASIS_API_KEY`: saved.
- `OASIS_ROOM_ID`: saved.
- `OASIS_AGENT_ID`: optional and not set. See 2d, step 2.

### 2d. To do for Oasis (in this order)
1. **Test the YES now.** Open the Approve page of an ad, click "Send to Oasis", then reply `YES looks good` in the room. The page must change to "YES from ..." in a few seconds. If it does not: open Base44 Dashboard, Logs, and look at the raw answer of the messages call. The likely cause is a field name (`sent_at`, `sender_type`) or the time compare.
2. **Add one AI teammate to the room** (for example "Creative Director"). Put its agent id in the secret `OASIS_AGENT_ID`. Our card then mentions it, and it answers in the room. This shows humans and agents in one room, which is the Oasis message.
3. **Test CHANGE.** Reply `CHANGE make the hook funnier`. The app must make a new cut and post a new card.
4. **Test the pause.** On the Live page click "Ask to pause" on a Stop ad and reply YES in the room.
5. **After the event: revoke the API key** (Oasis, Settings, API) and make a new one. The key was pasted into chats today.

### 2e. What to say to the Oasis judges
- "The AI crowd predicts. The human decides in Oasis. Real people prove it."
- "CHANGE in the room is a real command: the Director recuts the ad and posts a new card."
- "The app asks the room before it pauses real ad spend."

## 3. VEED: what it does in the product

Prize: Best use of VEED (API credits + VEED Pro). VEED is optional in the rules.

**The idea:** screen recordings and many ads are landscape. Feeds are vertical. VEED Reframe turns a landscape ad into a vertical 9:16 ad that follows the action, with captions from the speech.

### 3a. What is built
| Part | What it does |
|---|---|
| "Format" card on the Checks page | Reads the video size. If it is landscape, it shows "Feeds are vertical" and a button "Make it vertical with VEED" |
| `veedReframe({ variant_id })` | Sends the video URL to VEED Reframe with captions on. Saves the job id on the Variant |
| `veedPoll({ variant_id })` | Polls the job. When it is complete, it creates a new ad ("Ad A vertical") with the VEED video, copies the checks and marks the format and caption checks as passed |

### 3b. The API calls (verified in the VEED docs, api.veed.io/llms.txt)
- Header: `Authorization: Bearer <VEED_API_KEY>`
- Submit: `POST https://api.veed.io/v1/reframe` with `{ "video_url": "<public url>", "captions": "highlight", "accent_color": "#2B59FF" }`. Answer: `202` with `{ data: { job_id, status: "PROCESSING" } }`
- Poll: `GET https://api.veed.io/v1/reframe/{job_id}` until `status` is `COMPLETED` or `FAILED`. The result holds the output video URL.
- The input must be a landscape video with a video track and an audio track. The job takes a few minutes and costs about 50 credits.
- Other VEED models we do not use yet: dubbing (for example a Hindi version for the India section), clean audio, background removal, lipsync.

### 3c. To do for VEED
1. **Add the secret `VEED_API_KEY`** in Base44 (Dashboard, Secrets). It is not there yet, so the button gives "VEED is not connected yet."
2. **Test with one landscape clip with sound** (a Sportacle screen recording with voice). Upload it as an ad, open Checks, click "Make it vertical with VEED", wait a few minutes, then open the vertical cut.
3. **If the result URL is not found:** look in the Base44 logs for the raw `result` object and fix the field name in `veedPoll` (it tries `result.video_url`, `result.url`, `result.video.url`, `result.output_url`).
4. **Start the job before the demo.** It takes minutes, so do not wait for it on stage. Show the finished vertical cut.
5. **After the event: revoke the VEED key** and make a new one.

### 3d. What to say to the VEED judges
- "Our checks find that the ad is landscape. One click sends it to VEED Reframe, and a vertical captioned cut comes back as a new ad that the crowd can test."

## 4. Honest limits (do not hide them)
- The crowd is a screen, not a predictor. The AI scores each audience section, and the hall shows 1,000 simulated viewers drawn from those scores.
- The fixed cut is an edit list on the original video. The MP4 export in the browser is not verified.
- The Live page reads a Meta export today. A direct Meta connection needs a token in Secrets.
- The test ads in the app are simple text videos. Upload real Sportacle reels for the demo.

## 5. Submission
The submission text, the Loom script and the LinkedIn post are in `BGA-Submission.md` on Akhil's Desktop. Deadline: 4:00 PM. Submit by 3:45 PM.
