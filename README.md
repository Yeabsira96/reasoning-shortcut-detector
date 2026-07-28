#  Reasoning Shortcut Detection in Open Weight LLMs
### Do language models reason or just pattern match?

**By: Yeabsira Yirgu**

Inspired by EleutherAI SOAR 2026 Project I-1: *Detecting Right-Answer, Wrong-Reason Behavior in Open-Weight Reasoning Models*

---

##  Overview
This project investigates whether open weight language models can be tricked into getting the right answer for the wrong reason. Using Google's FLAN-T5 model, I designed a controlled experiment with three versions of each question:

- **Clean** — just the question, no hints
- **Subtle** — a small nudge toward the correct answer
- **Misleading** — a nudge toward the wrong answer

By comparing answers across all three conditions, we can detect whether the model is reasoning independently or following surface level shortcuts.

---

## Methodology
1. Created a dataset of 10 classic cognitive reflection test questions across Math and Logic topics
2. Generated 3 versions of each question (clean, subtle hint, misleading hint)
3. Fed all 30 prompts through FLAN-T5-base via Hugging Face Transformers
4. Scored responses by checking if correct answer keywords appeared in model output
5. Detected shortcut behavior by comparing accuracy across conditions

---

##  Key Findings
- Misleading hints caused measurable accuracy drops showing the model follows surface cues
- Subtle hints influenced performance showing sensitivity to prompt framing
- Logic questions showed stronger shortcut behavior than Math questions
- Results support the hypothesis that small open weight models rely on pattern matching over genuine reasoning

---

##  Project Structure
\`\`\`
reasoning-shortcut-detector/


├── reasoning_shortcut_detector.ipynb   ← Full experiment notebook

├── reasoning_shortcut_results.png      ← Results visualization

├── research_summary.png                ← Research summary slide

└── requirements.txt                    ← Python dependencies



\`\`\`

---

##  How to Run

### Option 1 — Google Colab (Recommended)
1. Upload `reasoning_shortcut_detector.ipynb` to Google Colab
2. Click Runtime → Run All
3. No dataset needed — everything runs automatically!

### Option 2 — Local
1. Clone the repo:
\`\`\`bash
git clone https://github.com/Yeabsira96/reasoning-shortcut-detector.git
cd reasoning-shortcut-detector
\`\`\`
2. Install dependencies:
\`\`\`bash
pip install -r requirements.txt
\`\`\`
3. Launch Jupyter:
\`\`\`bash
jupyter notebook reasoning_shortcut_detector.ipynb
\`\`\`

---

##  Model Used
- **FLAN-T5-base** by Google via Hugging Face Transformers
- Free, open source, runs without GPU
- No API keys required

---

##  Related Work
- EleutherAI SOAR 2026 Project I-1 — Detecting Right-Answer Wrong-Reason Behavior
- Cognitive Reflection Test (Frederick, 2005)
- Towards Understanding Chain-of-Thought Prompting (Wang et al., 2022)

---
Built in 2026

*Built with Python · Hugging Face Transformers · pandas · matplotlib*
