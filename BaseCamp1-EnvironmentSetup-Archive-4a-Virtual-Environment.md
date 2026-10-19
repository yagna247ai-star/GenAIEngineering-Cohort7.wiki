<div align="center">

<img src="https://raw.githubusercontent.com/yagna247ai-star/GenAIEngineering-Cohort7/main/./BaseCamp1-EnvironmentSetup/Archive/assets/genai-coaching-logo.svg" width="360" alt="GenAI Coaching — AI Accelerator Hub" />

# Virtual Environments — A Step-by-Step Model

> **GenAI Coaching × AI Accelerator Hub** — *White / Black / Gold Veranda* ` #0A0A0A ` ` #C9A86A ` ` #FFFFFF `  
> *Enterprise Corporate Training — Production-Grade • Weekend Quality 10-13 / 15-18 • Weekday 08:00-10:00*

</div>

---

> **GenAI Journey** · [← Prev](../../Week1-CodeAssistants/2_full_stack.md) · [Next →](5_Git_Concept.md)
>

## 📑 Contents
  - [Start: one global Python](#start-one-global-python)
- [Freeze it, replay it anywhere](#freeze-it-replay-it-anywhere)
- [One shared shelf for every project](#one-shared-shelf-for-every-project)
  - [Activation Challenge — Power Up Your venv](#activation-challenge-power-up-your-venv)

---


> [!TIP]
> **Corporate Tip — Deploy Ready**  
> Use this module as a standalone micro-module in your team stand-up. Have each learner demo the step live — corporate cohorts retain **3× more** when they teach back immediately. Pair with *ThinkPad TrackPoint* (hands on home row) + *Arc Weekend Space* (isolate work tabs).


GEN AI COACHING Unlock Your Elite Future · Powered by AI Accelerator Hub XP **0**

python // isolation model

# Virtual Environments

One Python installation, many projects. Step through what isolation actually buys you — then see what happens without it.

With venv (step run) Without venv

Step 1 of 10

### Start: one global Python

A single interpreter and its base package shelf. Nothing project-specific lives here yet.

← Prev Next → ▶ Play all ↻ Restart

Global Python 3.11

site-packages — base install only

not created yet

venv-a · classic-ml

python 3.11 (linked to global)

site-packages

— empty —

scikit-learn 1.3 pandas 1.5 numpy 1.23 matplotlib 3.7

app_a.py—

not created yet

venv-b · deep-learning

python 3.11 (linked to global)

site-packages

— empty —

torch 2.1 transformers 4.35 numpy 1.26 tokenizers 0.15

app_b.py—


> [!NOTE]
> **Quick Check — Quick Check · +25 XP** 🎯
>
> **What does creating a venv give you?**
>
> - [ ] A private site-packages per project — numpy 1.23 and 1.26 can coexist
> - [ ] A faster Python interpreter
> - [ ] A new Python version install
> - [ ] A cloud backup of your code
>
> <details><summary>✅ Reveal Answers — Quick Check</summary>
>
> - **What does creating a venv give you?** → *A private site-packages per project — numpy 1.23 and 1.26 can coexist* — Correct! Each venv is a private shelf — same package name, different versions, no clash.
>
> </details>


## Freeze it, replay it anywhere

A `requirements.txt` is a snapshot of venv-a's shelf — exact package + version pairs. Handed to an empty environment anywhere else, it rebuilds an identical shelf.

venv-a · classic-ml

scikit-learn==1.3  
pandas==1.5  
numpy==1.23  
matplotlib==3.7 

pip freeze > requirements.txt — written ✓

→

empty environment  
(new machine / new folder)

Quick Check · Reproducibility — requirements.txt +25 XP

What does pip freeze > requirements.txt capture?

Exact package==version pins to rebuild the same shelf elsewhere Only package names without versions Your Python installer executable Git commit history

No isolation

## One shared shelf for every project

Both projects install straight into the same global site-packages. The second install doesn't add a version — it overwrites the first one.

Global Python 3.11

site-packages — shared by everyone

site-packages

scikit-learn 1.3 pandas 1.5 numpy 1.26 matplotlib 3.7 torch 2.1 transformers 4.35 tokenizers 0.15

pip install numpy==1.26 → overwrote numpy 1.23. There is no second slot for it.

app_a.py (needs numpy 1.23)

✗ ImportError — incompatible numpy

app_b.py (needs numpy 1.26)

● running


> [!NOTE]
> **Quick Check — Quick Check · +25 XP** 🎯
>
> **What does pip freeze > requirements.txt capture?**
>
> - [ ] Exact package==version pins to rebuild the same shelf elsewhere
> - [ ] Only package names without versions
> - [ ] Your Python installer executable
> - [ ] Git commit history
>
> <details><summary>✅ Reveal Answers — Quick Check</summary>
>
> - **What does pip freeze > requirements.txt capture?** → *Exact package==version pins to rebuild the same shelf elsewhere* — Correct — a frozen manifest lets any empty env rebuild an identical shelf.
>
> </details>


---

<div align="center">

<img src="https://raw.githubusercontent.com/yagna247ai-star/GenAIEngineering-Cohort7/main/./BaseCamp1-EnvironmentSetup/Archive/assets/ai-accelerator-hub-logo.svg" width="180" alt="AI Accelerator Hub" />

*GenAI Learning · Powered by AI Accelerator Hub* — *Corporate Training • Production-Grade*

> *Source:* `BaseCamp1-EnvironmentSetup/Archive/4a_Virtual_Environment.html` → `BaseCamp1-EnvironmentSetup/Archive/4a_Virtual_Environment.md` | *Original HTML preserved* | *Gold `#C9A86A` Black `#0A0A0A` White `#FFFFFF`*


> **Continue your elite future** — Next up: *5 Git Concept*  
> [← Previous](../../Week1-CodeAssistants/2_full_stack.md) · [Continue →](5_Git_Concept.md)

</div>
