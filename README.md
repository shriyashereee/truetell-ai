# TrueTellAI

TrueTellAI is a browser-based scam and phishing detector I built with PyTorch and ONNX Runtime Web. Everything runs locally on your device through WebAssembly, so anything you paste in never leaves your browser.

**Live demo:** [shriyashereee.github.io/truetell-ai](https://shriyashereee.github.io/truetell-ai/)

---

## Why I built this

Most scam detectors either send your private texts to a third-party server or only look for basic spam keywords. I wanted something that runs privately in the browser and works the way people actually get scammed:

* **Multi-turn chats** that start off completely normal and slowly escalate into asking for a login code, gift card, or bank transfer.
* **Pasted emails or texts** where you never replied, so there is no back-and-forth conversation to track.
* **Quick summaries** when someone just types *"I got an email saying send my SSN to change my password, is this a scam?"*

## How it works

Both models run inside the browser on top of a single quantized **`all-MiniLM-L6-v2`** encoder (~23 MB, downloaded once and cached by Transformers.js). After the first load, both models initialize in about a second.

1. **DriftGuard v3 (`driftguard_v3.onnx`, 1.17 MB)**  
   A causal 2-layer GRU trained on 15,549 conversations from `shaw/scambench-training`. At each turn, it takes the 384-dim sentence embedding plus two drift signals: how much the message shifted from the previous turn ($1 - \cos(e_t, e_{t-1})$) and how far it has drifted from the start of the chat ($1 - \cos(e_t, e_0)$).

2. **SingleTurnGuard v1 (`singleturn_v1.onnx`, ~350 KB)**  
   When I tested DriftGuard v3 on single messages and pasted emails, it scored them way too low because a 1-turn input has zero conversation drift. To fix that, I trained a small PyTorch MLP (`384 -> 192 -> 64 -> 1`) on 15,116 examples combining SMS spam (`ucirvine/sms_spam`), phishing emails (`zefang-liu/phishing-email-dataset`), synthetic user summaries, and hard negatives (like cybersecurity class questions).

3. **Red-flag guardrails**  
   Alongside the neural scores, the frontend checks for high-severity combinations (like SSN requests, 6-digit OTP codes, gift cards, or crypto demands paired with urgency) so polite wording like a fake job offer cannot hide an obvious scam, while normal security questions stay marked Safe.

## Benchmarks

DriftGuard was tested on 1,909 unseen English conversations from `shaw/scambench-training` (with backend system prompts stripped). SingleTurnGuard was tested on a stratified unseen split of the 15,116-example single-turn dataset.

| Model | Test Acc | Test ROC-AUC | What I found |
| :--- | :---: | :---: | :--- |
| DriftGuard v1 (final-state GRU) | 88.95% | 0.9593 | 1.00% FPR on normal chats, but mid-chat scores bounced around |
| DriftGuard v2 (mean + max + last pooling) | 89.16% | 0.9633 | Best full-sequence ROC-AUC on the test split |
| **DriftGuard v3 (causal safe-prefix GRU)** | **89.37%** | **0.9611** | **Deployed here; smooth turn-by-turn curve and 0.43% FPR (3/699) at >=70%** |
| **SingleTurnGuard v1 (MiniLM MLP)** | **97.16%** | **0.9957** | **Deployed here; 0.89% Safe FPR at >=70% on emails, texts, and summaries** |
| Ablation (without hidden `verified_admin=true` cases) | 99.44% | 0.9998 | Confirmed the ~10% error ceiling came from hidden backend admin flags in the dataset |

### Risk zones

* **Safe (`0% - 39.9%`):** No sustained manipulation or scam signals detected.
* **Caution (`40% - 69.9%`):** Looks sensitive or urgent. Worth double-checking the sender through an official site or phone number.
* **High Risk (`70% - 100%`):** Strong scam or credential-theft signal. Do not share codes, passwords, SSNs, or send money.

## Files in this repo

```text
truetell-ai/
├── index.html                  # Web app + Dual ONNX WebAssembly inference
├── driftguard_v3.onnx          # Multi-turn GRU weights
├── singleturn_v1.onnx          # Single-message / email MLP weights
├── truetell_driftguard.ipynb   # Colab notebook for DriftGuard
├── truetell_singleturn.ipynb   # Colab notebook for SingleTurnGuard
└── README.md
```

## Running it locally

Browsers block loading local `.onnx` files directly over `file://`, so spin up a quick local server:

```bash
git clone [https://github.com/shriyashereee/truetell-ai.git](https://github.com/shriyashereee/truetell-ai.git)
cd truetell-ai
python3 -m http.server 8000
```

Then open `http://localhost:8000`.

## What's next

* [x] **Stage 1: DriftGuard v3 & SingleTurnGuard v1** — Multi-turn chat, email, and summary scam detection in the browser.
* [ ] **Stage 2: VoicePrint Radar (up next)** — AI voice-cloning detector using log-Mel spectrograms, a compact 2D CNN in PyTorch, and Grad-CAM overlays to show suspicious frequency bands.
* [ ] **Stage 3: CloakLens (planned)** — Low-visibility adversarial perturbations calibrated with SSIM to protect personal photos from unauthorized AI scraping.
