# X findings (Playwright, Dec 11 2026, main session)

## Models / predictors
- Higgsfield Virality Predictor (May 9 2026): upload clip up to 15 s -> viral potential, hook score, hold rate, heatmap of brain regions; via MCP/CLI and platform. https://x.com/higgsfield/status/2053139109074657482 (1.9M views)
- Higgsfield: Claude + Higgsfield MCP + Virality Predictor + Ad Reference loop. https://x.com/higgsfield_ai/status/2053195800097014139
- "How to abuse Higgsfield's Virality Predictor inside Claude" https://x.com/johnvirality/status/2053886483593875672
- GitHub: Vibha-Ramprakash/Higgsfield-Creative-Agency-Skill (19 stars) scores every video with Virality Predictor.

## Skills people share
- Machina (@EXM7777) open-sourced UGC factory: 4 skills (/ugc-teardown, /ugc-ref-prompt, scriptwriter, montage) + dashboard. Repo machina-exm/machinas-ugc-studio, MIT, 237 stars (Dec 11). https://x.com/EXM7777/status/2130026585709576278
- Content Engine skill (Scenario): drop a viral reel, maps it beat by beat, writes yours. https://x.com/yuzzy_ai/status/2129956202511552892
- OpenMontage (calesthio/OpenMontage): AGPL-3.0, ~87K stars, Claude Code video studio, 700+ skill files. https://x.com/undefinedKi/status/2110483138413801661
- David Shamon: 10+ Claude skills for ad creatives (yapper, static, native, video, UGC briefing). https://x.com/davidshamon_/status/2130595814531547333
- Ahad Shams: Creative Director with Claude, 10 jobs, 80 skills, human approves each call. https://x.com/spect3ral/status/2131383794573918520
- Mike Futia: Claude Code + Nano Banana 2 -> 40 static ads from a URL (114K views). https://x.com/mikefutia/status/2033258311907475830
- shreyvijayvargiya: 50 GitHub repos mapped into video-editing skills (hooks, shot selection, J-cuts, captions, QA). https://x.com/treyvijay/status/2126670261122711587
- Stijn Feijen: Claude scene-by-scene JSON from reference video -> MakeUGC/Seedance. https://x.com/spwfeijen/status/2131146707572248806
- Mau Baron: remake viral videos with AI, 2.5M-view example (paid partnership, 227K views). https://x.com/maubaron/status/2131057734518784088
- borja: AI copies the steps of viral hooks and misses what makes them work. https://x.com/borjafat/status/2127385945880080768
- Tobi: anti-AI-slop brand skill. https://x.com/tobiadonadon_/status/2130422810359087576

## Algorithm signals
- Mosseri (via Shevtsov Blog, Dec 6): 3 metrics for Reels reach: like rate, send rate, watch time. Sends matter more for new people; likes for followers. https://x.com/shevtsovblog/status/2129593890130862148
- One viral reel lifts the next ones (David Attias). https://x.com/david_attisaas/status/2128421073532145929
- TikTok "judges your first 500 views", every video starts from zero (Sulfur, Jul 14). https://x.com/sulfursz/status/2077096916278714455
- TikTok slideshows pushed hard in 2026 (Adrian Solarz). https://x.com/adriansolarzz/status/2049934006633021536
- YouTube changed Shorts view counting Mar 2025; first-frame counting for all formats Aug 2026. https://x.com/toptrendhints/status/2130871933965074525
- Nadia Zueva: test creative for $0 before spend. https://x.com/nestymee/status/2079959745591656519

## Web check (main session)
- Higgsfield Virality Predictor page: modeled audience, brain response map, virality score, peak hook timestamp, hold rate; "not a substitute for a real A/B test". https://higgsfield.ai/apps/virality-predictor
- Likely built on Meta TRIBE v2 (inferred, Higgsfield did not say). https://pasqualepillitteri.it/en/news/2273/higgsfield-virality-predictor-hook-score-hold-rate-2026
- KEY: arXiv 2607.01400 tested TRIBE global brain-response signal vs YouTube "most replayed" heatmaps: correlation absent. https://arxiv.org/abs/2607.01400
- Replicate community model on TRIBE v2 calls its score a heuristic. https://replicate.com/prakhar-bhartiya/meta-tribev2-social-media-content-signal/readme
- Skool post (undated): predictor free in experimental preview. https://www.skool.com/the-ai-advantage/higgsfield-virality-predictor-free-to-use-right-now
