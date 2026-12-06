# Darija training data — sources

Combined file: `darija-training-pairs.jsonl` — **3,495 pairs**, OpenAI fine-tuning format
`{"messages":[{"role":"user","content":"..."},{"role":"assistant","content":"..."}]}`.

Built 2026-12-06 from public GitHub / HuggingFace sources only (no sign-up, no payment,
no credentials). Assistant side is always Latin-script Moroccan Darija (Arabizi, 3/7/9).
Pairs are short and chat-style where the source allows it; see the per-source notes —
DODa and SILMA pairs are phrase/transliteration tasks, not full conversations, because
the public conversational Darija sets are either Arabic-script or private (see failed
sources below). All pairs were deduplicated and shuffled (seed 42).

Local raw downloads kept in this folder: `silma_train_clean_gold.jsonl` (19 MB),
`silma_arabizi_parallel.jsonl`, `silma_synthetic_cot.jsonl`, `silma_dataset_summary.json`.
(DODa and SFT-Mixture rows were fetched via the HuggingFace datasets-server API and
kept only in the combined file.)

## 1. DODa-10K — 1,484 pairs

- URL: https://huggingface.co/datasets/MBZUAI-Paris/DODa-10K
- License: CC-BY-NC-4.0 (stated on the dataset card)
- What it is: 10,000 real Moroccan Darija phrases with Arabic script, Latin script,
  English, French and MSA versions.
- How pairs were built: English phrase (user) → `Darija_latin` (assistant).
  Fetched the first 1,500 rows via the datasets-server API; 16 dropped
  (duplicates / empty / profanity filter).
- Format note: phrase-level, mostly statements; 283/1,500 are questions.

Samples:

```json
{"user": "They're hiding something, I'm sure!", "assistant": "homa mkhbbyin chi haja, ana mti99en!"}
{"user": "It's obvious they're trying to keep their cool.", "assistant": "bayna homa tay7awlo ib9aw mbrrdin."}
{"user": "the hotels don't seem very comfortable.", "assistant": "loTilat mabaynach fihom mori7in bzzaf."}
{"user": "he is probably about to be laid off by head office!", "assistant": "ghaliban ayejriw elih men lfou9"}
{"user": "Of course he's depressive!", "assistant": "Tab3an rah mkta2eb!"}
```

## 2. SILMA / moroccan-darija-llm-dataset (vext-ma) — 1,999 pairs

- URL: https://huggingface.co/datasets/vext-ma/moroccan-darija-llm-dataset
  (formerly `abdnaouri/moroccan-darija-llm-dataset` — renamed; the old name redirects)
- License: not stated in the repo (no LICENSE file, no license on the dataset card)
- What it is: 53,331 cleaned Darija samples (`train_clean_gold.jsonl`, 38,088 rows).
  Only the `darija_to_arabizi` category (6,276 rows) has Latin-script responses:
  2,708 of them passed the Latin-Darija check. All other categories are Arabic
  script (transliteration, translation, storytelling, QA) or English.
- How pairs were built: task instruction in Arabic script (user) → Latin Darija
  response (assistant). Random sample of 2,000 of the 2,708 Latin responses
  (seed 42); 1 dropped in cleaning.
- Format note: transliteration-task pairs, not conversations — they teach the model
  to produce authentic Latin Darija forms.

Samples:

```json
{"user": "كتب هاد العبارة بالدارجة المغربية بحروف الأرابيزي (Latin script): \"مالنا علا هاد لحالا\"", "assistant": "malna 3la had lhala"}
{"user": "كتب هاد العبارة بالدارجة المغربية بحروف الأرابيزي (Latin script): \"بغيت ناخود كادو\"", "assistant": "bghit nakhod kado"}
{"user": "كتب هاد العبارة بالدارجة المغربية بحروف الأرابيزي (Latin script): \"نديو لباكييا ديال تعام أُنتهناو\"", "assistant": "ndiw lbakiya dyal t3am onthnaw"}
{"user": "كتب هاد العبارة بالدارجة المغربية بحروف الأرابيزي (Latin script): \"شرحي ليا هاد لمسألا هادي\"", "assistant": "chr7i lia had lmes2ala hadi"}
{"user": "كتب هاد العبارة بالدارجة المغربية بحروف الأرابيزي (Latin script): \"ماعارفش علاش دويتو\"", "assistant": "ma3arefch 3lach dwitou"}
```

## 3. Darija-SFT-Mixture (MBZUAI-Paris) — 12 pairs

- URL: https://huggingface.co/datasets/MBZUAI-Paris/Darija-SFT-Mixture
- License: ODC-By (stated on the dataset card)
- What it is: 458K instruction rows (`messages` in OpenAI format, mostly Arabic
  script: translation, story continuation, QA, CoT).
- How pairs were built: sampled 2,700 rows at random offsets via the
  datasets-server API; kept only rows whose final assistant message is Latin
  Darija (≤300 chars). Only 15 found (~0.5% yield — almost everything is Arabic
  script), 12 kept after cleaning. All come from the `doda` sub-dataset
  (transliteration tasks, DODa-derived).
- Format note: transliteration-task pairs, same nature as the SILMA ones.

Samples:

```json
{"user": "كتب هادشي بالحروف ديال الفرنسية:\nكان عندي جتيماع معا صوكاينا ف ء:00, أُ ماكانحملش نكون معطّل!", "assistant": "kan 3ndi jtima3 m3a Soukaina f 2:00, o makan7mlch nkon m3TTel!"}
{"user": "كتب هادشي بالحروف ديال الفرنسية:\nأُه, واش شفتي!", "assistant": "oh, wach chfti!"}
{"user": "و هادشي زادا:\nمشا ل السينيما لاربع اللي فات", "assistant": "mcha l ssinima larbe3 lli fat"}
{"user": "كتب هادشي بالحروف ديال الفرنسية:\nعلاش كادن بلي درت هادشي?", "assistant": "3lach kadn bli dert hadchi?"}
{"user": "كتب هادشي بالحروف ديال الفرنسية:\nهادي طاريقا راإعا باش تحسّن لعالاقات تلخدما", "assistant": "hadi Tari9a ra2i3a bach t7ssen l3ala9at tlkhdma"}
```

## Failed / not usable sources

### JakMa Darija pairs — 0 pairs (private dataset)

- Repo: https://github.com/samielakkad/ai-llm-agents-jakma-engine
- Adapter: https://huggingface.co/samielakkad1/jakma-darija-A-adapter
- Why it failed: `docs/DARIJA-LORA.md` in the repo states the ~53,325 conversational
  pairs live in `data/finetune/` in **the private repo** ("kept private because some
  synthetic templates derive from real worker descriptions on jak.ma"). The public
  repo has no pair files; only the LoRA adapter weights are public. Nothing to
  download.

### MoulSot transcriptions — 0 pairs (no transcript files in repo)

- Repo: https://github.com/atlasia-ma/MoulSot
- Why it failed: the repo contains only the pipeline code (`crawl.py`,
  `transcriber.py`, `data/configs.py`) and no transcription data files. Getting
  pairs would require running the YouTube crawl + Whisper transcription pipeline,
  not a download. Long-form speech transcripts would also be a poor fit for
  short chat-style pairs.

## Quality check (2026-12-06)

- Format: 3,495/3,495 lines valid JSON, `{"messages":[{user},{assistant}]}`, 0 errors.
- Assistant replies containing Arabic script: **0 / 3,495**.
- Assistant reply length: min 2 chars, median 25, max 127.
- Random sample of 20 pairs (seed 123): **20/20 are real Latin Darija** on
  inspection (e.g. `ntfraj fih had lila`, `bghit kter mn hadchi`,
  `kan 3ndi jtima3 m3a Soukaina f 2:00…`).
- Automated Latin-Darija heuristic flags 3,146/3,495 (90%). The 349 unflagged
  replies are also real Darija on inspection (`bslama`, `machi mochkil`,
  `kimma katgoul`, `maf8mtch`, …) — the heuristic's marker list is too narrow,
  it undercounts; it does not indicate non-Darija content.
- Caveat: this file teaches Latin Darija *forms* (phrase + transliteration
  tasks). True multi-turn Darija conversations are not in the public sources
  above — the user's own chat/WhatsApp pairs (`ismail-chat-pairs.jsonl`,
  `whatsapp-0711667099-pairs.jsonl`) remain the only conversational source and
  should be mixed in for style.
