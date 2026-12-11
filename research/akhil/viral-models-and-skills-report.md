# Viral models, agent skills and short-form virality: final report (Dec 11, 2026)

## 1. The answer

- **Two signals to combine.** Use the Google ABCDs Detector as the rule check. Use Gemini 3 Flash with the persona crowd as the ranking and explanation layer. Both are Apache-2.0 or pay-per-token, both are self-serve, and both cost under $0.01 for each 30-second reel.
- **Proof.** No model or tool has independent proof that it predicts real views, retention or sales. The Kantar "30% lift" figure is a prediction from Kantar's own model, and nobody has replicated it. Call the product "a screen, not a predictor". Use your real tracked clicks and the Oasis human approval as the human anchor.
- **Shared skills.** People share many hook and script skills. Most are small and new. The large packs are coreyhaines31/marketingskills (65.7K stars) and Jakeschincariol/instagram-agent-skill (12.9K stars). We found no open ad pre-testing skill that people use.
- **What makes a video spread in 2026.** Three things matter most: watch time and completion, private shares (DM and copy link), and a hook in the first 2 to 3 seconds. X gives copy-link shares a weight of 20 and likes a weight of 0.5. Mosseri tells new creators to watch sends per reach.

## 2. Ranked recommendations

**1. Combine ABCDs Detector with a Gemini 3 Flash persona crowd. Label the result a pre-screen.**
- **Why.** These are the only two parts we can use today with a clear license and a self-serve API.
  - ABCDs is Apache-2.0, runs on the Gemini API, and checks 11 universal and 18 Shorts features ([repo](https://github.com/google-marketing-solutions/abcds-detector)).
  - Gemini takes raw video with audio. It uses about 100 video tokens per second at default resolution and 32 audio tokens per second ([docs](https://aistudio.google.com/docs/video-understanding)).
  - A 30-second reel costs about $0.004 on 3 Flash and $0.002 on 3.1 Flash-Lite ([pricing](https://aistudio.google.com/docs/pricing)). This is our own calculation. It assumes 500 output tokens and excludes thinking tokens.
- **Evidence limits.**
  - The ABCDs repo shows no accuracy numbers.
  - The Kantar figure (11,000 ads, 30% short-term sales likelihood) is modeled, not measured ([Kantar](https://www.kantar.com/uki/industries/technology-and-telecoms/validating-googles-abcd-framework-with-the-power-of-artificial-intelligence)).
  - No study tests a checklist plus a persona panel against real results.
- **Expected effect.** This is a strong, honest demo. Its value as a real predictor is unknown.
- **Confidence:** medium as a demo, low as a predictor. **Effort:** small.

**2. Calibrate the persona crowd on real human data. Do not only add more personas.**
- **Why.** Studies show that LLM persona crowds have the problems below:
  - They compress variance. Within-respondent SD was 0.79 against 1.19 for humans ([arXiv 2608.14606](https://arxiv.org/abs/2608.14606)).
  - They make gaps between segments 2 to 4 times too large ([arXiv 2607.26348](https://arxiv.org/abs/2607.26348)).
  - They drift further from reality when the LLM writes more of the persona text ([arXiv 2503.16527](https://arxiv.org/html/2503.16527)).
  - Off-the-shelf multimodal LLMs can label ad features with the wrong sign until you fine-tune them on human labels ([Overgoor et al.](https://scholar.smu.edu/business_marketing_research/59/)).
- **What helps.** The best positive result (about 90% of human test-retest reliability) used a special text-to-rating method (SSR) on product concepts, not on ads ([arXiv 2510.08338](https://arxiv.org/abs/2510.08338)). Averaging human and machine forecasts beats either one alone ([Schoenegger et al.](https://arxiv.org/abs/2402.19379)).
- **Action.** Weight or correct the crowd score with your real tracked clicks and the Oasis approvals. Show the crowd as a ranking and a set of reasons, not as a forecast.
- **Confidence:** medium. **Effort:** small to medium.

**3. Score each reel on the signals that the platforms name.**
- **X.** X publishes its weights in open code (Apache-2.0): copy-link share 20.0, reply 5.0, DM share 5.0, follow 4.0, like 0.5, report -234, mute -58.8 ([xai-org/x-algorithm](https://github.com/xai-org/x-algorithm), read through a [ppc.land summary](https://ppc.land/x-gives-copy-link-shares-a-feed-weight-of-20-against-0-5-for-likes/)). The weights multiply predicted probabilities, so they are not effect ratios.
- **Instagram.** Mosseri named watch time, likes and sends as the top three signals. He told creators to track average watch time, likes per reach and sends per reach. He said sends matter slightly more for non-follower reach ([Social Media Today](https://www.socialmediatoday.com/news/instagram-shares-algorithm-2025/738034/)).
- **TikTok.** TikTok lists the predicted actions (like, share, comment, skip, not interested, follow, watch time, completion) but no weights ([TikTok](https://www.tiktok.com/transparency/en/recommendation-system/)).
- **YouTube Shorts.** YouTube shows a "Viewed vs swiped away" number for Shorts ([YouTube Help](https://support.google.com/youtube/answer/12220281)).
- **Action.** Ask the crowd for "would you send this to a friend", "would you watch to the end" and "would you swipe in 2 seconds". Do not ask only "do you like it".
- **Confidence:** high for which signals matter, low for exact weights outside X. **Effort:** small.

**4. Add a hook and creative rule set to the rule check. Label the source of each rule.**
Platform claims:
- TikTok says 50% of ad impact comes in the first 2 seconds and 90% of recall in the first 6 seconds ([TikTok](https://ads.tiktok.com/business/vi/blog/mediascience-study-brands-memorable-tiktok)).
- Meta and Toluna studied about 100 ads. Brand and core message within 5 seconds made strong purchase intent 1.7 times more likely. Native style beat polished style, and emoji use gave a 2.5 times uplift ([Toluna](https://tolunacorporate.com/what-makes-short-form-video-ads-work-meta-toluna-study/)).

Creator data:
- Paddy Galloway studied 5,400 Shorts. Shorts with a viewed rate under 60% rarely did well. The best sat at 70 to 90% ([thread](https://threadreaderapp.com/thread/1646898356419981315.html)).

Peer-reviewed:
- Emotions with high arousal (awe, anger, anxiety) spread more than sadness ([Berger and Milkman](https://faculty.wharton.upenn.edu/wp-content/uploads/2011/11/Virality.pdf)).

Weak or second-hand:
- Captions help ([3Play](https://www.3playmedia.com/blog/take-your-video-ads-to-the-next-level-with-captions/)).

**Confidence:** medium. **Effort:** small.

**5. Copy the useful parts of shared skills. Do not install a large pack for the demo.**
- vyralcontent/content-skills (MIT, 374 stars) has a three-layer hook rule (visual, verbal, on-screen text) and an archetype menu. It also returns a batch of 6 to 10 hooks across 3 or more archetypes. It says it does "pattern-matching, not prediction" ([SKILL.md](https://raw.githubusercontent.com/vyralcontent/content-skills/main/skills/viral-hooks/SKILL.md)).
- UGC Machine has the scene-by-scene Gemini ad analysis pattern ([repo](https://github.com/cth9191/UGC-Machine)).

**Confidence:** high that these exist. They have no proven effect. **Effort:** small.

**6. For Sportacle: post often, use the face and honest formats, and boost only reels that already work.**
- **Our own data.** In our own reels, the face plus honest or failure formats did best. The counts are small. (Exact numbers are kept private.)
- **Indie cases.** Mortal Rite got 126M views from 253 videos with no paid ads. Its best videos had a visible dev face and subtitles. Only about 1 in 2,000 viewers wishlisted ([Game Developer](https://www.gamedeveloper.com/game-platforms/this-game-used-tiktok-to-get-120m-views-60k-steam-wishlists-)). DREADMOOR says "algorithms rarely reward you immediately" ([GWO](https://gameworldobserver.com/2026/05/21/case-study-how-dreadmoor-reached-200000-wishlists-and-where-they-came-from)).
- **Spark Ads.** Spark Ads put paid engagement on the original post ([TikTok](https://ads.tiktok.com/resources/help/article/spark-ads)).

**Note:** check the traffic sources before any claim about organic growth. Say "89,000 players."

**Confidence:** medium. **Effort:** small, but it needs steady effort.

## 3. What the best products and repos actually do

- **ABCDs Detector.** It runs Gemini on a video and checks Google's ABCD features (Attention, Branding, Connection, Direction). There are 11 universal checks, 18 for Shorts and 5 for partnerships. It needs Python 3.11+, a GCP project and a Gemini key.
- **LMM-EVQA (ICCV VQualA 2025 winner).**
  - **What it does.** It fine-tunes VideoLLaMA2-7B-AV and Qwen2.5-VL-7B to predict ECR (the share of viewers who watch at least 5 seconds) on 90,000 Snapchat videos. Test SROCC is 0.691 for the audio model and 0.665 for Qwen. The ensemble reaches 0.707 ([paper](https://arxiv.org/html/2508.02516v2)).
  - **Limits.** The README says Apache-2.0, but the weights are on Baidu Yun and training needs 2 to 8 A800 GPUs. The SnapUGC listing shows CC BY-NC-SA, so commercial use is unclear ([repo](https://github.com/sunwei925/LMM-EVQA)).
- **Kantar LINK AI.** It scores 180 creative features. Kantar reports two different results:
  - 224 ads, where the top third gave 15 times more sales than the bottom third.
  - 8,500 ads, where the top third gave 37% more incremental sales ([Kantar](https://kantar.com/inspiration/agile-market-research/can-ai-really-decode-creative-effectiveness)).
  - Both results are vendor-reported. The price is not public.
- **Neurons Predict.** It makes eye-tracking-style heatmaps and accepts video by VAST. Its accuracy claims are its own, and the API page says only "Get in touch" ([Neurons](https://www.neuronsinc.com/api)).
- **Other paid tools.**
  - Brainsight is the only paid attention tool with a listed price: about 199 to 229 EUR a month on third-party pages. It makes static heatmaps.
  - Vidmob has a scoring API that returns a score from 1 to 100. Its price is not public.
  - TikTok Symphony generates content. It does not score content.
  - Meta Advantage+ gives no score for each creative.
- **coreyhaines31/marketingskills (65,753 stars, MIT).** It has about 55 skills. Its ad-creative skill reads performance data (CSV or API) and has a generate mode and an iterate mode ([repo](https://github.com/coreyhaines31/marketingskills)).
- **Jakeschincariol/instagram-agent-skill (12,974 stars, created Sep 2026).** It has 13 skills: Reels from 26 scored hook formulas, a viral research ranking, a caption linter and a humanizer. It has only one push, so we cannot confirm that its growth is organic ([repo](https://github.com/Jakeschincariol/instagram-agent-skill)).
- **n8n UGC templates.** These generate ads with Sora 2, Veo 3, Gemini and ElevenLabs. They cost about $0.50 to $1.00 for each 12-second Sora video. Some add Discord or email approval ([n8n 9432](https://n8n.io/workflows/9432-generate-ugc-marketing-videos-for-ecommerce-with-sora-2-and-gemini/)).
- **Ad pre-testing repos.** They are weak. AdTestPro has 17 stars and is unfinished ([repo](https://github.com/AnanyaP-WDW/AdTestPro)). pretestads-agent-scripts has 0 stars and is a client for a paid service.
- **Install counts.** These are low. The skills.sh viral-hooks page shows 11 installs. viral-tiktok-hooks shows 536 installs, and it is about carousels, not video ([skills.sh](https://www.skills.sh/gonzalochale/skills/viral-tiktok-hooks)).

## 4. Where the evidence disagrees, and what we do not know

**Neutral evidence on attention tools**
- The ARF study is a test across many vendors. Phase 2 (12 vendors, 32 ads) found only "potential correlations" between attention and sales ([ARF Phase 2](https://rss.globenewswire.com/news-release/2024/05/16/2883720/0/en/The-Advertising-Research-Foundation-Unveils-Findings-From-Attention-Measurement-Validation-Initiative-Phase-Two-Report.html)).
- Phase 3 (June 2026) found that results often differ by platform and placement. It found no simple one-to-one link between attention and lift. It also says media weight, reach and frequency are critical ([ARF Phase 3](https://thearf.org/wp-content/uploads/2026/06/Attention-Phase-3-Press-Release-June-2026_FINAL_CLEAN.pdf)).

**Persona panels**
- One paper finds that personas match human purchase intent for product concepts.
- The audits find that personas fail when they must predict individuals or subgroups.
- An average of many different models helps. Many personas from one model share that model's bias.

**Hook window**
- TikTok says 3 seconds for the proposition and 6 seconds for recall.
- Instagram says 3 seconds.
- Meta and Toluna say 5 seconds for the brand.
- One single-advertiser test says to hold the product back for 5 to 7 seconds.

**Instagram sends**
- Blogs call sends "the strongest signal". Mosseri said "slightly more important" for non-follower reach.
- The "3 to 5 times likes" figure comes from CreatorFlow, not from Instagram.
- Uppbeat (Nov 3 2026) quotes Mosseri: sends per reach is "probably one of the most important metrics" for a new creator ([Uppbeat](https://uppbeat.io/blog/creator-news/whats-working-on-instagram-right-now-carousels-and-sends-says-adam-mosseri)).

**Old numbers**
- The 2023 X weights (reply 13.5, report -369) are old. Use the 2026 file.
- The older Gemini rate of 258 tokens per second is old. Use about 100 tokens per second.

**TikTok hook guidance**
- The official TikTok Creative Codes deck is from May 2023. It uses stats from 2020 and 2021 and says "the first six seconds are vital".
- The advice to change the first 3 seconds when thumbstop is low comes from a June 2024 agency webinar. It is not official TikTok guidance ([deck](https://www.tiktok.com/business/library/Creative_Codes_May_2023.pdf)).

**What we do not know**
- We found no open model with proven correlation to real Reels or TikTok views outside Snapchat Spotlight.
- We found no independent replication of the Kantar ABCD figure.
- We found no study that shows Gemini predicts retention.
- We found no study of a checklist plus a persona panel against real outcomes.
- We found no weights for Instagram, TikTok or YouTube.
- We have no live TikTok Creative Center data for Dec 2026. The workflow agents did not use Playwright, so the main session must do that pass.
- We have no Sportacle per-reel views or retention, and no split of the 89,000 players by source.

## 5. Cheap experiments with our own data

1. **Back-test on our reels (about 1 hour, under $1).**
   - Export all 40 Sportacle reels from Instagram Insights with views, likes, sends and average watch time.
   - Run ABCDs and the Gemini crowd on each file.
   - Compute the Spearman correlation for each signal against the real numbers.
   - Today we have likes for only 7 reels. At n=7, rho must be about 0.79 to be significant, so the test needs all 40.
2. **Pick the crowd question.** Use the same 40 reels. Compare "would you send this" with "do you like it" as crowd questions. Keep the question that ranks closer to real sends per reach.
3. **Calibrate on live clicks.** At the hackathon, put 5 to 10 creatives behind the real tracked-click links. Compare the crowd rank with the click rank. Show this gap on stage as the reason for the human anchor.
4. **Test one hook rule.** Post two cuts of the same reel, one with a face-and-honest hook in the first 2 seconds and one with a gameplay-first hook. If possible, post them as Trial Reels. Compare the viewed-vs-swiped rate and sends per reach.
5. **Boost only proven reels.** Boost only a reel that already beats our own average on organic sends. Then measure finished matches for each dollar, not cost per click.
## 6. Main-session X and web pass (Playwright, Dec 11)

Full notes: `x-raw/x-findings.md`.

- **Higgsfield Virality Predictor (May 2026).** It gives a viral score, a hook score, a hold rate and a brain heatmap for clips up to 15 s, through the web, a CLI and an MCP ([post](https://x.com/higgsfield/status/2053139109074657482), [page](https://higgsfield.ai/apps/virality-predictor)). It looks like it is built on Meta TRIBE v2 (inferred). Its own page says it is "not a substitute for a real A/B test".
- **TRIBE brain signal vs real replays.** arXiv 2607.01400 tested the global TRIBE brain-response signal against YouTube "most replayed" heatmaps and found no correlation ([paper](https://arxiv.org/abs/2607.01400)). This confirms that we drop TRIBE from the product.
- **Machina UGC Studio.** machina-exm/machinas-ugc-studio: MIT, 237 stars, 4 skills (teardown, ref-to-prompt, scriptwriter, montage) and a local board ([post](https://x.com/EXM7777/status/2130026585709576278)). Its teardown skill is the closest open match to our "why did this ad win" step.
- **OpenMontage.** calesthio/OpenMontage: AGPL-3.0, about 87K stars, a Claude Code video studio with 700+ skill files. AGPL means our code must be open if we ship it inside a product.
- **Mosseri (via Shevtsov Blog, Dec 6).** The 3 metrics for Reels reach are like rate, send rate and watch time. Sends matter more for reaching new people.
