# M3-AGENT

## Status: Demonstration — small scale

A long-term memory demo for a guardian companion. It keeps a diary of
episodes — what was seen, heard and done — as plain files on this
device, and later answers questions from that diary, quoting the
episode it rests on so the memory can be checked, not just trusted.

This status is only as far as the recorded run proves (see
`docs/DEMO-RESULTS.md`). It is not the upstream's real-time
multimodal system, and it never claims to be.

## The QUENNE direction

Memory is the heart of the Training Facility: our student minds learn
by curriculum and keep report cards of what they have learned. An
agent that truly remembers what it has seen and heard is a natural
next study for that house. This demonstration is the small, honest
first step on that road: memory you can open, read and edit by hand.

## What works (proven by the run)

- **Episodic memory as a plain file.** `episodes.jsonl` holds 16
  episodes (2026-10-05 to 2026-11-18), one readable line each: date,
  people, place, text note, and — on some episodes — an image
  caption and/or an audio transcript. The sample life is original and
  fictional: a guardian companion's weeks with Mara, Jun, Aya and Lito.
- **Recall with citations.** A question is matched against the stored
  episodes (TF-IDF word matching, the same pattern as our Wave 1
  RAG-ANYTHING) and the best episode is quoted word for word with its
  citation, like `[E02 · 2026-10-07]`, plus a note of which stored
  field matched.
- **Multimodal fields really count.** One test question can only be
  answered from an image caption (the turquoise lid of Mara's
  medicine box) and one only from an audio transcript (Jun's words
  about generator fuel). Both pass.
- **Honest "not in memory".** A question about something never stored
  is answered plainly — no guessing.
- **Adding truly persists.** The `add` command appends a new episode
  to the plain file; a fresh run reads it back and recalls it. The
  test proves this on a temporary copy, so the shipped sample stays
  clean.
- **Timeline and summary.** Episodes listed in date order; people,
  places and dates counted from the stored notes.
- **Filters.** Recall can be narrowed by person and by date range.

## How to run

Pure Python 3 standard library. No installs, no network, nothing
leaves the device.

```
python3 memory.py timeline
python3 memory.py summary
python3 memory.py recall "What did the photo show about Mara's medicine box?"
python3 memory.py recall "sandbags" --person Jun
python3 memory.py recall "hall" --after 2026-11-01 --before 2026-11-30
python3 memory.py add --date 2026-11-20 --people "Aya Mori" \
    --place "Lighthouse Steps" --text "What happened, in plain words." \
    --caption "Optional stored photo caption." \
    --transcript "Optional stored voice transcript."
python3 run_demo.py            # the full test harness
python3 run_demo.py --write    # tests + refresh docs/DEMO-RESULTS.md
```

Use `--file other-episodes.jsonl` before the command to keep a
separate memory file.

## Tested — real numbers

Run on December 15, 2026 (`python3 run_demo.py --write`, full record
in `docs/DEMO-RESULTS.md`):

- 16 shipped episodes; 5 carry an image caption, 3 carry an audio
  transcript.
- **10/10 checks passed**: 9 recall questions (each checked for the
  expected episode as top citation and expected words in the quoted
  answer), including the caption-only question, the transcript-only
  question and the not-in-memory question, plus 1 add-then-recall
  persistence check on a temporary copy.

## Honest ceilings — read this plainly

- **Retrieval over stored notes. No learning, no training, no
  language model.** The program does not understand; it matches words
  and quotes records.
- **Captions and transcripts are stored text descriptions.** No
  vision model and no speech model runs in this edition. A photo or a
  voice note must first be turned into words by a person or another
  tool; this demo remembers the words.
- Word matching has word-matching limits: a question using none of
  the stored words will honestly answer "Not in memory", even if a
  human would see the connection.
- Small scale by design: 16 fictional episodes prove the road, not a
  lifetime of memory.

## Upstream credit

This foundation studies and prepares around an open-source work that
is **not ours**:

- **Upstream project:** M3-Agent (ByteDance-Seed)
- **Upstream home:** https://github.com/ByteDance-Seed/m3-agent
- **Upstream license:** Apache License 2.0

All credit for the upstream work belongs to its authors. No upstream
code is copied into this repository, and nothing here presents their
work as ours. Before any future use, the upstream license must be
read and followed in full.

## In this repository

- `README.md` — this paper
- `memory.py` — the memory engine and command line (our own code)
- `episodes.jsonl` — the sample episodic memory, plain and editable
- `run_demo.py` — test harness (10 checks, PASS/FAIL)
- `docs/DEMO-RESULTS.md` — the recorded real run
- `docs/WAVE-PLAN.md` — the Wave 2 plan and its true results
- `docs/FOUNDATION-NOTES.md` — the founding notes, kept as written
- `LICENSE-NOTE.md` — whose words are whose, in plain language

---

*Founded by Nick Santiago · QUENNE Initiative · December 14, 2026.
Demonstration edition built December 15, 2026 — small scale, honestly
labelled. Every invention tells a story. Every story protects a life.*
