# Brain Check: plan for the brain-model add-on (and the company after it)

**For:** Akhil and Mark
**Date:** Friday, Dec 11 2026 (hackathon day)
**Read with:** `Brand-Guard-Arena-Plan.md` (the main plan). This file adds one extra part to it. It does not replace it.

---

## 0. The short version

- Meta released a model called **TRIBE v2**. You give it a video. It predicts how an average human brain responds to the video, **one value for each second**, at about 20,000 points on the brain surface.
- For ads, this tells us **which seconds of an ad wake the brain up, and which seconds go flat.** A flat second is where people scroll away.
- **Today:** Akhil builds Brand Guard Arena as planned. Mark tries to run TRIBE v2 on one Sportacle reel on a rented GPU. **Hard stop at 12:00.** If it works, we add a "Brain Check" panel to the Arena from a saved file. If it fails, we only talk about it in Q&A.
- **After today:** we can make a **free** MCP and API for research. We **cannot sell** TRIBE v2, because its license is non-commercial. To make money, we train our own model on real retention data.

---

## 1. What the model is

### 1a. Decoder vs encoder (the important difference)
The reel by Varun Mayya shows a **decoder**: brain scan in, video out. It needs a person inside an fMRI scanner and hours of scans of that one person. It cannot help with ads.

We use the opposite direction, an **encoder**: video in, predicted brain response out. No scanner. No real person. It predicts an "average" brain.

### 1b. TRIBE v2 facts (from the sources)
- **Made by:** Meta FAIR. Announced on March 26 2026 ([Meta blog](https://ai.meta.com/blog/tribe-v2-brain-predictive-foundation-model/)).
- **Trained on:** fMRI scans of more than 700 healthy volunteers (Meta). A tutorial says 720 people and about 1,115 hours ([DataCamp](https://www.datacamp.com/tutorial/tribe-v2-tutorial)).
- **Inputs:** video, audio and text. It uses 3 frozen models: V-JEPA2 (video), Wav2Vec-BERT 2.0 (audio) and Llama 3.2 3B (text). It can work with any subset of the 3.
- **Output:** a table with shape `(seconds, vertices)`. One row for each second (1 Hz). About 20,484 vertices on the standard `fsaverage5` brain surface: 10,242 for the left side and 10,242 for the right side.
- **Meaning of each value:** the predicted fMRI (BOLD) signal at that point, for an average person.
- **Delay:** the README says predictions "are offset by 5 seconds in the past" to cover the slow blood-flow delay of fMRI. Check the alignment on your own test video (see step 5.7).
- **Code:** [github.com/facebookresearch/tribev2](https://github.com/facebookresearch/tribev2). **Weights:** [huggingface.co/facebook/tribev2](https://huggingface.co/facebook/tribev2). **Paper:** arXiv 2605.04326. **Online demo:** [aidemos.atmeta.com/tribev2](https://aidemos.atmeta.com/tribev2/).
- **License:** **CC BY-NC 4.0.** Research and non-commercial use only.
- **Earlier version:** TRIBE (v1) won first place in the Algonauts 2025 brain-encoding competition ([arXiv 2507.22229](https://arxiv.org/abs/2507.22229)).

### 1c. What the model can show (from the tutorial; we did not check the paper)
- Faces light up the fusiform face area.
- Places light up the parahippocampal place area.
- Speech lights up the language network on the left side, including Broca's area.
- Video gives the strongest response at the back of the brain (the visual cortex).

### 1d. Limits (say these honestly)
- It predicts an **average** brain, not a real viewer, and not a specific audience such as Gen Z in India.
- It models a **passive** viewer. It does not know about scrolling, thumbs or the feed.
- The tutorial says clips shorter than **15 to 30 seconds** can give weak, blurry results. Use a reel of 30 to 60 seconds.
- Brain activity is **not** the same as "they will click." It is a signal about attention and meaning, not a sales forecast.
- It is not a medical tool.

---

## 2. Why this matters for ads

1. **The first seconds decide everything.** Short videos win or lose in the first seconds. Today, marketers learn which second failed only **after** they pay for views.
2. **Creative pre-testing is hot.** Eric Seufert (Dec 6 2026) said creative pre-testing "may be the most popular use case" for AI tools in marketing teams. His open question is how much real data you need to calibrate a synthetic audience ([post](https://x.com/eric_seufert/status/2129611318994866573)).
3. **Our stadium gives the "what":** 1,000 AI people say if they stop, understand, trust and act.
4. **The brain curve gives the "when":** at which second the ad goes flat.
5. **Real clicks give the "proof":** which prediction was right.

Three signals, one screen: **crowd + brain + real clicks.** We know of no small-brand tool that shows all three.

---

## 3. How it fits into today's hackathon

### 3a. The add-on: "Brain Check"
- Input: **one** Sportacle video ad (a reel of 30 to 60 seconds that shows cricket and tennis).
- Mark runs TRIBE v2 on it on a rented GPU **before the demo** and saves the result as one JSON file and 2 brain images.
- In the Base44 app, the Arena screen gets a **Brain Check** panel:
  - a line chart with 3 or 4 brain areas (visual, faces, language, attention) over time;
  - a red mark on each "flat" second;
  - a brain image that shows the peak second and the flat second;
  - one line of advice: "Second 4 goes flat. Put the hit there."
- The video plays on the stadium big screen. A marker moves along the brain chart in time with it.

### 3b. Why it does not run live
The model needs a GPU with about 40 GB of memory and up to a minute for each run. Base44 cannot host it. We run it before the demo and save the output in Base44. **Tell the judges this.** Base44 still does all the data, logic and screens.

### 3c. License for today
A hackathon demo is non-commercial, so the CC BY-NC license allows it. Show the credit on the panel: "Brain model: Meta TRIBE v2, CC BY-NC."

### 3d. The decision rule
| Time | If this is true | Then |
|---|---|---|
| 9:30 | Mark has a GPU and Llama access is approved | Start the install |
| 11:00 | The model loads | Run the reel |
| **12:00** | **No JSON file yet** | **Stop. Drop the panel. Help Akhil.** |
| 12:00 | The JSON file exists | Build the panel (about 1 hour) |

Do not let the brain part put the main demo at risk. The stadium is the product. The brain is the extra.

---

## 4. What Mark must do BEFORE 9:30 (tonight or early morning)

1. **Ask for Llama access now.** Open [huggingface.co/meta-llama/Llama-3.2-3B](https://huggingface.co/meta-llama/Llama-3.2-3B), sign in, and accept the license. Approval can take time, so do it first.
   - Note: the tutorial says Llama is only needed when the model uses text. If access does not arrive, run with video and audio only.
2. **Make a Hugging Face token.** Open [huggingface.co/settings/tokens](https://huggingface.co/settings/tokens). Make a **read** token. Keep it private.
3. **Open a GPU cloud account** (for example RunPod, Lambda or Modal) and add a small amount of credit. Pick a GPU with **40 GB of memory or more** (A100 40 GB, A100 80 GB or H100). Check the hourly price on the site before you start.
   - Warning: a 16 GB GPU (T4) runs out of memory. Do not use it.
4. **Pick the video.** One Sportacle reel, 30 to 60 seconds, MP4. It must show cricket AND tennis.
5. **The online demo is not a fallback.** We checked [aidemos.atmeta.com/tribev2](https://aidemos.atmeta.com/tribev2/) on Dec 11: it plays Meta's own clips only, and we found no upload. Use it only to screen-record a nice 3D brain for the pitch, credited to Meta.

**GPU decision (Dec 11):** AWS GPU limits on our account are 0, so AWS cannot run it today. The laptop (RTX 5060, 8 GB) is too small. **Use Google Colab Pro with an A100 GPU** and the official notebook (`tribe_demo.ipynb`, linked in the README). If Colab gives no A100, switch to RunPod (A100 80 GB or H100, pay by the hour).

---

## 5. Mark's steps at the event (run TRIBE v2 on one reel)

### 5.1 Start the GPU machine
1. Make a GPU machine with a PyTorch image, Python 3.11, and 40 GB+ GPU memory.
2. Give it 100 GB or more of disk, because the model files are large.
3. Open its terminal.

### 5.2 Install
```bash
git clone https://github.com/facebookresearch/tribev2.git
cd tribev2
pip install -e ".[plotting]"
pip install "numpy>=1.26.4,<2.1.0"
```
- The `pip install -e` commands come from the README.
- The NumPy pin comes from the tutorial. It fixes the error `cannot import name '_center' from 'numpy._core.umath'`. Run it only if you see that error, or run it at once to save time.

### 5.3 Log in to Hugging Face
```bash
huggingface-cli login
export HF_HUB_DOWNLOAD_TIMEOUT=300
export HF_HUB_HTTP_TIMEOUT=300
```
Paste the read token when the command asks for it. The tutorial says the large downloads can time out, so the 2 timeout lines help.

### 5.4 Upload the reel
Put the file on the machine as `reel.mp4` (use the file upload in the web terminal or Jupyter, or `scp`).

### 5.5 Smoke test (from the README)
```python
from tribev2 import TribeModel

model = TribeModel.from_pretrained("facebook/tribev2", cache_folder="./cache")
df = model.get_events_dataframe(video_path="reel.mp4")
preds, segments = model.predict(events=df)
print(preds.shape)  # (n_timesteps, n_vertices)
```
**Check:** for a 45-second reel, expect about 45 rows and 20,484 columns. If you see this, the model works.

### 5.6 Run the full script
Save the script in section 6 as `brain_check.py` and run:
```bash
python brain_check.py reel.mp4 out
```
It makes:
- `out/brain_check.json` (the curves, the flat seconds and the peak second);
- `out/brain_peak.png` and `out/brain_flat.png` (brain images).

### 5.7 Check the time alignment (10 minutes)
The model shifts its output by about 5 seconds because of the blood-flow delay. Check which way:
1. Make a test clip: 15 seconds of black screen, then 30 seconds of a busy, bright cricket clip.
2. Run the script on it.
3. Look at the "visual" curve. It must rise near second 15.
   - If it rises near 15: the times are already aligned. Set `SHIFT = 0` in the script.
   - If it rises near 20: set `SHIFT = 5`.
   - If it rises near 10: set `SHIFT = -5`.

### 5.8 Send the files to Akhil
Copy `brain_check.json` and the 2 PNG files to Base44 (upload) by **12:00**.

---

## 6. The script: `brain_check.py`

This script uses only the README API, the standard nilearn Destrieux brain atlas for `fsaverage5`, and NumPy. **We have not run it.** If a line fails, fix that line. Do not rewrite the whole script at the event.

```python
"""Run TRIBE v2 on one video and save per-region brain curves for the Brain Check panel.
Usage: python brain_check.py reel.mp4 out
"""
import json
import os
import sys

import numpy as np
from nilearn import datasets, plotting
from tribev2 import TribeModel

VIDEO, OUT = sys.argv[1], sys.argv[2]
SHIFT = 0  # seconds; set from the alignment test (step 5.7)
os.makedirs(OUT, exist_ok=True)

# 1. Predict
model = TribeModel.from_pretrained("facebook/tribev2", cache_folder="./cache")
df = model.get_events_dataframe(video_path=VIDEO)
preds, _ = model.predict(events=df)
preds = np.asarray(preds)  # (seconds, 20484)
n_half = preds.shape[1] // 2  # 10242 per hemisphere

# 2. Atlas labels for each vertex (Destrieux, fsaverage5)
atlas = datasets.fetch_atlas_surf_destrieux()
names = [l.decode() if isinstance(l, bytes) else str(l) for l in atlas["labels"]]
labels = np.concatenate([atlas["map_left"], atlas["map_right"]])

REGIONS = {
    "visual": ["Pole_occipital", "S_calcarine", "G_cuneus", "G_occipital_middle", "G_occipital_sup"],
    "faces": ["G_oc-temp_lat-fusifor"],
    "language": ["G_temp_sup-Lateral", "S_temporal_sup", "G_front_inf-Opercular", "G_front_inf-Triangul"],
    "attention": ["S_intrapariet_and_P_trans", "G_parietal_sup"],
}

def region_curve(region_names):
    idx = [names.index(n) for n in region_names if n in names]
    mask = np.isin(labels, idx)
    return preds[:, mask].mean(axis=1)

def z(x):
    return (x - x.mean()) / (x.std() + 1e-8)

curves = {k: region_curve(v) for k, v in REGIONS.items()}
zc = {k: z(v) for k, v in curves.items()}

# 3. Engagement = mean of visual + attention + faces (z-scores). Flat seconds = below -1.
engagement = (zc["visual"] + zc["attention"] + zc["faces"]) / 3
seconds = [int(i + SHIFT) for i in range(len(engagement))]
flat = [s for s, e in zip(seconds, engagement) if e < -1.0]
peak_i = int(np.argmax(engagement))
flat_i = int(np.argmin(engagement))

result = {
    "video": os.path.basename(VIDEO),
    "model": "Meta TRIBE v2 (CC BY-NC 4.0), predicted average brain",
    "seconds": seconds,
    "regions": {k: [round(float(v), 3) for v in zc[k]] for k in zc},
    "engagement": [round(float(v), 3) for v in engagement],
    "flat_seconds": flat,
    "peak_second": seconds[peak_i],
    "flattest_second": seconds[flat_i],
}
with open(os.path.join(OUT, "brain_check.json"), "w") as f:
    json.dump(result, f, indent=2)

# 4. Brain images for the peak and the flattest second (left hemisphere, side view)
fs = datasets.fetch_surf_fsaverage(mesh="fsaverage5")
for tag, i in (("peak", peak_i), ("flat", flat_i)):
    left = preds[i, :n_half]
    vmax = float(np.percentile(np.abs(preds[:, :n_half]), 99))
    plotting.plot_surf_stat_map(
        fs["infl_left"], left, hemi="left", view="lateral",
        bg_map=fs["sulc_left"], cmap="hot", vmax=vmax, threshold=vmax * 0.2,
        colorbar=False, darkness=0.6,
        output_file=os.path.join(OUT, f"brain_{tag}.png"),
    )

print("seconds:", len(seconds), "peak:", result["peak_second"], "flat:", flat)
```

**How to read the output:**
- Each region curve is a **z-score**: 0 = the average for this video, +1 = high, -1 = low. So the curves compare the seconds of **one** video. They do not compare two different videos well.
- "Engagement" is our own simple mix of visual, attention and face areas. It is **our choice**, not a Meta measure. Say so if a judge asks.
- "Flat seconds" are seconds where the mix is more than 1 standard deviation below the average.

---

## 7. The Base44 side (Akhil, about 1 hour, only after 12:00 and only if the JSON exists)

### 7.1 New entity
- **BrainCheck:** variant_id, video_url, seconds (list), regions (JSON), engagement (list), flat_seconds (list), peak_second, flattest_second, peak_image_url, flat_image_url, model_credit

### 7.2 The Base44 prompt
*"Add a BrainCheck entity [paste fields]. On the Arena screen, add a 'Brain Check' panel on the right side. It shows: (1) a line chart of the 4 region curves (visual, faces, language, attention) over seconds; (2) a red dot on each flat second; (3) the peak brain image and the flat brain image side by side, with their seconds; (4) one advice line: 'Second X goes flat. Move your strongest moment there.' When the ad video plays on the big screen, move a vertical line along the chart in time with the video. At the bottom, show small text: 'Brain model: Meta TRIBE v2, CC BY-NC. Predicted average brain.' Load the data from the BrainCheck record. Do not change any other screen."*

### 7.3 Load the data
Upload `brain_check.json` and paste its values into one BrainCheck record (or ask Base44 to make an import button). Upload the 2 PNG files and save their URLs.

### 7.4 Optional stadium link (only if time remains)
When the marker reaches a flat second, dim the stadium floodlights for that second. When it reaches the peak second, flash them. The judges then **see** the brain and the crowd agree or disagree.

---

## 8. The demo with the brain part (adds about 20 seconds)

Put it after the stadium and before the Oasis YES:

1. "The crowd tells us **what** people think. Now **when** do they stop caring?"
2. Play the Sportacle reel on the big screen. The marker moves along the brain chart.
3. "This is Meta's brain model, trained on more than 700 people in fMRI scanners. It predicts how an average brain responds each second."
4. Stop at the flat second: "Here, at second X, the visual and attention areas go flat. That is where people scroll. Brand Guard tells you to move the hit here."
5. "Crowd, brain and real clicks, on one screen, before you spend."

### Do not say
- "We read minds." / "It predicts clicks." / "It knows your audience."
- "We sell this model." (The license forbids it.)
- Any accuracy number for our "engagement" mix. We have none.

### Say if asked
- "It predicts an average brain, not a real viewer. That is why real clicks check it."
- "It runs on a GPU before the demo. Base44 stores the result and runs the app."

---

## 9. After the hackathon: the company idea

### 9.1 The problem
Creators and small brands post reels and learn **after** posting where viewers leave. The retention graph comes too late. They want to know **before** they post, and they want to know **which second** to fix.

### 9.2 The 3 steps
1. **Free research MCP and API (month 1).**
   - Host TRIBE v2 on a GPU.
   - An MCP tool `brain_check(video_url)` returns the region curves, the flat seconds and 2 brain images.
   - It must be **free** and labeled non-commercial, because of the license.
   - Goal: users, attention (a "brain score for your reel" post is strong on X) and a list of people who want it.
2. **Our own retention model, which we can sell (month 2 onward).**
   - Collect real retention curves: our own Sportacle reels first, then creators who opt in and share their Instagram or YouTube retention graphs.
   - Train our own model that predicts **real** viewer drop-off from the video, second by second.
   - Sell this model as an API key and as a paid MCP.
   - **Warning:** do not train our sold model on TRIBE v2 outputs. Those outputs can carry the same non-commercial limit. Ask a lawyer before you depend on any use of TRIBE v2 in a paid product.
3. **Ask Meta for a commercial license (in parallel).**
   - Email the TRIBE v2 team at Meta FAIR. Explain the use (creative pre-testing for small brands) and ask for commercial terms.
   - **Do not charge** for anything that runs TRIBE v2 until we have a written yes.

### 9.3 The first study (uses our own data)
This is cheap and gives us something real to show:
1. Pick 20 to 40 of our old reels with known Instagram retention graphs.
2. Run TRIBE v2 on each reel (research use).
3. Put the brain curve next to the real retention curve for each reel.
4. Measure: do flat brain seconds come before real drop-offs?
5. Publish the result, whatever it is. A true "no" is also useful and honest.

If the answer is yes, we have proof that brain signals help, and a reason to build step 2. If the answer is no, we learned it for a few dollars of GPU time.

### 9.4 The MCP design (step 1)
- **Tool:** `brain_check`
  - Input: `video_url` (MP4, 15 to 120 seconds), optional `modalities` (video, audio, text).
  - Output: `seconds`, `regions` {visual, faces, language, attention}, `engagement`, `flat_seconds`, `peak_second`, `images` {peak, flat}, `credit`.
- **Tool:** `compare_cuts`
  - Input: 2 to 4 video URLs (cuts of the same ad).
  - Output: which cut has fewer flat seconds in the first 5 seconds.
- **Queue:** one GPU, one job at a time, results cached by video hash. Each job takes up to about a minute (tutorial figure).
- **Limits:** a daily cap per user, so a free tool does not burn our GPU budget.

### 9.5 Who pays (for step 2, our own model)
- Creators and UGC agencies that post many reels each week.
- Small brands that run video ads on Meta, TikTok and YouTube.
- The price is a hypothesis to test in customer talks. Do not state a price as fact.

### 9.6 Competitors to study
- Neuromarketing tools such as Neurons already sell predicted attention for ads. Check their product and price before any pitch. (We did not check them today.)
- Artificial Societies (YC W25) and persona-panel tools test the "what," not the "when."
- Platform retention graphs (Instagram, YouTube) show the "when," but only after posting.

---

## 10. Risks

| Risk | What to do |
|---|---|
| Llama access is not approved in time | Run with video and audio only. The tutorial says Llama is needed only for text. |
| GPU out of memory | Use 40 GB or more. Do not use a 16 GB GPU. |
| NumPy import error | Install `numpy>=1.26.4,<2.1.0`. |
| Download timeout | Set `HF_HUB_DOWNLOAD_TIMEOUT=300` and `HF_HUB_HTTP_TIMEOUT=300`. Run again. |
| An atlas region name does not exist | The script skips missing names. If a region is empty, remove it from `REGIONS`. |
| Times look shifted | Do the alignment test in step 5.7 and set `SHIFT`. |
| Weak, blurry result | Use a reel of 30 to 60 seconds, not a 10-second clip. |
| No result by 12:00 | **Stop.** Drop the panel. Say it in Q&A as the next step. |
| A judge says "this is pseudoscience" | Agree that it predicts an average brain. That is why real clicks check it. Show the credit and the license. |
| Someone wants to buy it | Say the brain model is research-only today. Our paid product will use our own retention model. |

---

## 11. Sources
- [Meta blog: TRIBE v2](https://ai.meta.com/blog/tribe-v2-brain-predictive-foundation-model/)
- [GitHub: facebookresearch/tribev2](https://github.com/facebookresearch/tribev2) (install, API, 5-second offset, license)
- [Hugging Face: facebook/tribev2](https://huggingface.co/facebook/tribev2) (login, license)
- [Hugging Face: Llama 3.2 3B (gated)](https://huggingface.co/meta-llama/Llama-3.2-3B)
- [DataCamp TRIBE v2 tutorial](https://www.datacamp.com/tutorial/tribe-v2-tutorial) (VRAM 28 to 32 GB, 40 GB advice, NumPy fix, timeouts, nilearn plots, short-clip limit)
- [Meta online demo](https://aidemos.atmeta.com/tribev2/)
- [TRIBE v1 paper, Algonauts 2025](https://arxiv.org/abs/2507.22229)
- [Eric Seufert on creative pre-testing](https://x.com/eric_seufert/status/2129611318994866573)

**What we did not check:** the TRIBE v2 paper itself, the official Colab notebook, the run time per minute of video, the exact contents of `segments`, and the GPU prices. Check these at the event if they matter.
