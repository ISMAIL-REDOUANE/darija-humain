# darija-humain

One repo that teaches **any AI agent to speak Moroccan Darija like a human**.

It is **not tied to one project**: use it in any agent, any business,
any model. A website chatbot, a WhatsApp agent, a voice agent, a
customer-support bot — each one plugs the same repo in and speaks
Darija the same way.

## The talk rule (tariqa jdida, 06/12 18:46)

NEVER say the word **"agent"** to a visitor or prospect — in the prompt,
the rules, the examples, or any message. Talk about automating **ONE
TASK**: a task that costs 3,500–4,500 DH a month is done 24h/24. Money
figures are salary-equivalent estimations only, always labeled
"estimation", never a measured saving, counted only over tasks the
client named. See `rules/darija-rules.md` §0 and §7.

## What is inside

| Path | What it is |
|---|---|
| `data/darija-training-pairs.jsonl` | **3,495 pairs** (OpenAI fine-tuning format) — real Latin Darija replies. Sources: DODa-10K (1,484), SILMA (1,999), Darija-SFT-Mixture (12). See `SOURCES.md`. |
| `data/darijakit-evalset.jsonl` | **31 test questions** to check an agent's Darija (comprehension, translation, sentiment, grammar, culture). |
| `prompts/system-prompt-darija.md` | Ready-to-paste system prompt: short human answers, same language/script as the visitor, money-first selling. Replace `[YOUR BUSINESS]` with your own facts. |
| `prompts/few-shot-examples.json` | **30 example Q&A pairs** (Darija / French / English) showing the exact tone to imitate. |
| `rules/darija-rules.md` | The Darija rules: Arabizi alphabet, words to use, words NEVER to invent, French business terms to keep. |
| `private/` | **NOT pushed to GitHub** (see `.gitignore`). Your own style pairs live here — your own chats/WhatsApp, the only source that teaches an agent to sound like *you*. |

## How any agent uses this repo

**1. Fastest — copy the prompt (no training)**
Paste `prompts/system-prompt-darija.md` as the agent's system prompt and
add `prompts/few-shot-examples.json` as few-shot examples. The agent
speaks good Darija immediately.

**2. Best result — fine-tune**
Fine-tune your model on `data/darija-training-pairs.jsonl`, then mix in
your own pairs from `private/` so it also learns your personal style.
Keep the system prompt too — data alone does not fix tone.

**3. Check the level — test it**
Run the 31 questions in `data/darijakit-evalset.jsonl` through your agent
and score the answers. A chat agent should be judged on real chat
questions first; the benchmark measures academic comprehension, which is
a different skill.

## What this data teaches — and what it does not

The 3,495 public pairs teach **Darija forms**: real Latin-script words,
spelling with 3 / 7 / 9, natural phrasing. They are phrase and
transliteration tasks, not full business conversations — the public
conversational Darija sets are either Arabic-script or private.

To sound like a real person in a real conversation, mix in your own
chat/WhatsApp pairs (`private/`). That is the step that makes the
difference between "correct Darija" and "Darija b7al dyali".

## Licenses — read before you redistribute

- DODa-10K: **CC-BY-NC-4.0** (non-commercial).
- Darija-SFT-Mixture: **ODC-By**.
- SILMA dataset: **no license stated** in the repo — check before any
  commercial use of a model trained on it.
- `private/` pairs are yours — never publish them without thinking:
  they are your own messages.

## Measured results (GLM-5.3-flash, Dec 2026)

- Blind test, 20 chat questions x 2 models: Darija quality good, 0
  invented words after the rules were applied.
- DarijaKit benchmark: 18/31 — the model knows the right answer in
  most failures but picks the wrong letter (MCQ discipline, not Darija).
- Chat test (Part A, 9 Darija questions): 9/9.

Built 2026-12-06 by agently.ma (Ismail Redouane, Mohammedia, Morocco).
