# The work-split plan vs our research

Compares `plan/01-what-we-build-FINAL.md` and `plan/02-base44-kickoff-and-split.md` with `research/01` to `05`. Written Dec 11 2026, about 12:15.

## Where they agree (no action)
- Rules: Base44 + Oasis as core, 4:00 PM hard deadline, top 5 demo at 5:30, 4 judging criteria at 25% each.
- Track 4, and the "an agency would say 'we already do that'" warning is answered with the full loop.
- Brain Check / TRIBE is archived, not built today.
- Submit by 3:45; freeze at 3:20; LinkedIn post with the 5 tags.
- Honest crowd framing: "a screen, not a predictor"; no accuracy numbers.
- Best use of VEED is targeted.
- No coupon codes are in the public repo (checked).

## Where the plan differs from what research suggested

### 1. Scope went up, not down
Research (03, 04) said winners do **one workflow well**, and the biggest risk is a shallow demo across too many features. The plan **adds** harder parts:
- The input is now **a video ad**, not generated text/image variants.
- **ABCD Coach** (Google's ad rules) on top of Brand Guard.
- **autoFix**: the AI edits the video (VEED), then the stadium re-tests the new cut.
- A public **vote page** + QR, plus `go` click links.

Two of these rest on **unconfirmed** facts: video input to `InvokeLLM` (fallback: 1 frame a second + transcript) and VEED editing (fallback: a pre-rendered cut). The plan has fallbacks and a cut order, which is good.
**Suggestion:** decide by **1:00 PM** whether video input works. If it does not, switch to frames at once rather than at 2:15.

### 2. Oasis is "core" in the text, but thin in the prompts
Plan 01 §7b says: the brief starts in Oasis, a "Creative Director" agent posts each cut, the human decides there, and results come back there. **Prompt M3 only builds** "Base44 posts a message + polls for a YES reply."
Gaps:
- **No Oasis teammate (agent) is created or used.** The Oasis API has `POST /organizations/{org_id}/agents`, tasks and workflows (`research/05`). Without a teammate, Oasis is a chat relay, and the Oasis CTO is judging "how well Oasis is put to work."
- **The brief does not start in Oasis** in any prompt.
- **Results do not go back to the room** in any prompt.
- The API key **acts as the person who made it**. Our card will appear as Mark, not as an agent, and `pollApproval` must not read our own card or Mark's messages as the human YES. Have **Akhil** reply YES in the demo, or match on the author.
- The endpoints are now **confirmed** from the docs (`research/05`), so the "from a summary, check" note can go. The API **cannot approve** and has **no webhooks**; only `GET pending-approvals` exists. The plan's message-based YES is the right path.

**Suggestion, add an M3b (about 20 min):**
1. Create one Oasis teammate "Creative Director" in the room (via the UI or `POST /agents`), with the Sportacle brand rules in its instructions.
2. `pollBrief`: read room messages that start with "BRIEF:" and create a Brief (source "oasis").
3. `postResults`: after the votes, post "Cut 2: crowd predicted X, the room picked Y" to the room.
4. If the teammate's "Ask first" approval card works, also read `GET /organizations/{org_id}/pending-approvals`.

### 3. Judges not in the plan
- The official page lists 4 more judges: **Mateo Pedro (Lance), Jalphy Saint-Louis (feel sceen.), Anubhav Sigdel (Head of Engineering, Lora), Daniyal Bilal (Infinite Pulse Media)**. Akhil's `event-page-rules.md` has them; plan 01 does not use them.
- Judge notes from `research/02` that the pitch should use:
  - **Adam Harder (InPress)** is the most likely to attack synthetic viewers. Lead with "the room's real votes check the crowd."
  - **Zuber Seth (Creia, supplement brand)** is the target user. A health-claim rule example would land.
  - About half the panel is creator/UGC/brand people: the fixed cut must look good.
  - Two engineers (Anand, Anubhav) will ask what is real compute: say "20 parallel AI calls, 50 viewers each."

### 4. Facts the plan does not have
- **Each track has its own winner** (Challenge tab). We compete in track 4 *and* for Overall. Amounts per track: ask on Discord.
- **Base44 Accelerator applications close Dec 12** (tomorrow). Ore Segal (Base44) judges. Say "we're applying" on stage, and apply tonight.
- The name **"BrandGuard"** is used by an existing brand-compliance AI company. Consider a different product name, or check before the pitch.

### 5. Small things
- Timeline puts **M3 (Oasis) at 1:45**. Because Oasis is a hard rule, do a 5-minute smoke test (post one message from a Base44 function) **right after the skeleton**, not at 1:45.
- `go` redirects to livewebtennis.com; make sure that is the Sportacle URL you want judges to land on.
- The plan says a "real Instagram post" proves results. If that post isn't live with real numbers by 3:20, drop it from the pitch.

## Bottom line
The split (Akhil = UI, Mark = backend, shared entities, a function contract) is solid and matches the official rules. The two changes worth making now:
1. **Make Oasis really core:** add a teammate, the brief from the room, results back to the room (M3b).
2. **Decide on the video path by 1:00 PM** so the riskiest new scope doesn't eat the afternoon.
