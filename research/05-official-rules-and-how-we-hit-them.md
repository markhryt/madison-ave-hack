# Official rules, judging and submission, and how Brand Guard Arena hits each one

Source: the localhost:nyc hackathon page (all tabs), read Dec 11 2026 ~12:00. This page is the official source; it overrides the Luma page and the team plan where they differ.

## Hard rules (break one and we are out)
- **Must be built on Base44 AND use Oasis as a core part of the product.** Oasis is not optional and not just a prize. VEED is optional.
- All code written today. Research beforehand is fine.
- **Submit by 4:00 PM ET. Late = not judged.**
- At least one of us in person to demo.
- A public GitHub repo **or** a published Base44 app link (we should give both).
- AI coding tools allowed; the idea and creative direction must be ours.

## Schedule
| Time | What |
|---|---|
| 1:00 PM | Lunch |
| **4:00 PM** | **Submission deadline, hacking ends** |
| 4:15 PM | Judging (all teams) |
| 5:30 PM | Final round: **top 5 teams demo live** |
| 6:00 PM | Winners announced |

We are **Team 18** (Akhil + Mark).

## Prizes
- **Each track has its own winner** (the Challenge tab says so). Prize amounts per track are not listed; ask on Discord.
- 1st Place Overall: $1,000
- Best use of Oasis: $500 + $1,000 Oasis credits
- **Best use of VEED: $100 VEED API credits + $20 VEED AI credits + 3 months VEED Pro** (new; not in the team plan)
- Best Content: $150
- Oasis, VEED and Best Content are open to every team on top of its track. **Tick them on the submission form.**

## Judging criteria (each scored out of 5, 25% each)
| Criterion | What they ask | How we hit it | What to show |
|---|---|---|---|
| **Design** | Would a real user enjoy it? Clear interface, fast time to value, can the user see how it works? | One-line brief → 6 ads in seconds. Red/green badges with the exact quoted words. The stadium makes the AI's reasoning visible by section. | Time to value under 30 s. Every verdict shows *why*. |
| **Uniqueness** | Is this something only AI can do? Specific, surprising ideas. | 1,000 AI viewers + a brand-rule judge + a human YES + real clicks in one loop. Surprising: judges' own phone clicks light up seats. | Don't pitch it as "a brand-safety checker" (crowded). Pitch the closed loop: predicted vs real. |
| **Technical execution** | Works live on real data, not a mockup. Handles bad inputs. How well Base44 **and Oasis** are put to work. | Real Sportacle brand rules, real generation, real ratings, real Oasis room, real clicks. | Show a bad input handled (an ad that breaks 2 rules; an empty or vague brief). Show Oasis doing real work, not a button. |
| **Business execution** | A company, not a project. Real customer, market, way to make money. | Customer: the one marketer at a small brand (and small agencies). $99/mo per brand vs ~$5k/mo testing. First user: Sportacle (89K players). | Quotes from people in the room today. Name a payer and a price. |

The Challenge tab also warns: "If an ad agency would look at your demo and say 'we already do that,' pick a harder problem." Agencies already do brand review and creative testing by hand. **Our answer: they do it for $5k/month in days; we do it in minutes for $99, and we prove it with real clicks.**

## Submission form (prepare these now; one submission per team, anyone can edit until 4:00)
Required:
1. Project name
2. Track: **The Creative Department**
3. Team name
4. Project description, **50 to 300 words**: what it does, who it is for, how we built it
5. **Demo video link (Loom preferred), showing the product working live**
6. Published Base44 app link (or GitHub)
7. **"How did you use Base44 and Oasis?": show where each does real work**
8. SDKs used: Base44, Oasis (+ VEED if used)

Optional: public GitHub repo, LinkedIn post link (Best Content), cover image.

The organizers' note: "A great submission shows a working product on real data, not a mockup, and makes the case that it's a company, not a project."

## Best Content (easy $150)
- A LinkedIn post about what we built or our day. Photos, a demo clip or a behind-the-scenes story all count.
- **Must be live by 4:00 PM** and tag: Plug and Play, Base44, localhost:nyc, Somya Gupta, Olivia Iarmak (links on the Resources tab).
- Paste the link into the submission form.

## Judges: corrections and additions vs `02-judges.md`
The official overview lists 4 more judges and full names:
- **Mateo Pedro**, Founder at Lance
- **Jalphy Saint-Louis**, Co-founder and CEO at feel sceen.
- **Anubhav Sigdel**, Head of Engineering at Lora
- Daniyal is **Daniyal Bilal**, Founder at Infinite Pulse Media
- Aditya is **Aditya Mahapatra**, Founder at Augmentum Media
- Taylor Nelson is Product Marketing **Lead** at Olyzon

(Not yet researched: Lance, feel sceen., Lora.)

## Oasis: what the API really offers (from joinoasis.com/docs/api)
Base URL `https://api.joinoasis.com/api/v1`, header `X-API-Key`. The key acts as its creator with owner access to the workspace, so keep it in Base44 secrets only.

| Area | Endpoints |
|---|---|
| Workspace | `GET /me/organization` (gives `org_id`) |
| Teammates (AI agents) | list / create / get / update / delete: `/organizations/{org_id}/agents`, `/agents/{agent_id}` |
| Tasks | list / create / get / update / archive: `/organizations/{org_id}/tasks[/{task_id}]` |
| Workflows (schedules) | list / create / get / update / delete: `/organizations/{org_id}/schedules[/{id}]` |
| Rooms | list / create: `/organizations/{org_id}/rooms`; delete: `/rooms/{room_id}` |
| Messages | `GET` and `POST /rooms/{room_id}/messages` |
| Members | `GET /organizations/{org_id}/members` |
| Approvals | `GET /organizations/{org_id}/pending-approvals` (list only) |

Facts that change the plan:
- **The API can only list pending approvals; it cannot approve.** The human approves inside Oasis. That is what we want: the YES really happens in Oasis.
- **No webhooks** are documented, so Base44 polls (messages and pending approvals) every few seconds.
- There is also an **MCP** for Oasis (docs/mcp) and a **Tool Reference** (docs/tool-reference) to check what teammates can do.

## How to make Oasis "a core part of the product" (not one button)
The rules require Oasis to be core, and Technical Execution scores "how well Oasis is put to work." Proposed design:

1. **A "Brand Room" per brand in Oasis.** On brand setup, Base44 calls `POST /rooms` to create it and adds the marketer and teammates.
2. **AI teammates with one job each** (created via `POST /agents`): *Brand Guard* (holds the brand rules in its memory), *Hook Coach* and *Claims Check*. These are the "field judges" from the plan, now living in Oasis.
3. **Each passed variant becomes an Oasis task** (`POST /tasks`) and a room message with the image, text, crowd score and the guard's notes. The teammates add their one-line verdicts in the room, so the human approves with full context.
4. **The human YES happens in Oasis.** Base44 polls `pending-approvals` and room `messages`. On YES it creates the Approval record, the tracked link and the QR code. Fallback: a "YES" reply in the room.
5. **Results go back to the room.** When clicks arrive, a Base44 function posts "Variant B: predicted 34%, real 41% from 17 clicks" to the room. The loop closes where the team works.
6. Optional: a **workflow** (`/schedules`) that posts a daily results digest to the room.

Pitch line: **"Base44 is the product. Oasis is where the team and the agents decide."**

## Base44 must carry the real logic
- Entities, backend functions (generate, guard, fix, runArena, sendToOasis, pollOasis, go redirect), the screens, hosting and the published link.
- Say clearly in the form which parts run where.

## VEED (optional, extra prize)
- Use VEED to turn the approved variant into a short captioned video, or reframe it for every placement (Reels, Stories, feed).
- It also makes our demo video fast. Codes are on the Resources tab, valid Dec 10–12, first 80 redemptions only.
- **Only add it if the core loop works by ~2:30 PM.**

## What to cut or move, given the official rules
1. **Oasis moves from "prize extra" to "must be core".** Do it early (it was planned for 13:00–14:15; start the room + message test now).
2. **Brain Check / TRIBE: drop it for today** unless the JSON already exists. It is not in any criterion, and the clock is short.
3. **Freeze by 3:15 PM**, record the Loom, write the 300-word description, post on LinkedIn, and submit by **3:45 PM**, not 4:00.
4. Prepare the 5:30 PM live demo in case we make the top 5.
