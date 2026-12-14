# Wave Plan — M3-AGENT

Part of the **Multimodal Foundations Program** (founder's order, Dec 15, 2026):
build the buildable foundation repositories into working editions, in waves,
honestly labelled at their true scale. Wave 1 (LOCALMIND / PRIVATE-DOCUMENT-QA,
MINICPM-OCR, RAG-ANYTHING) was built first. This repository is **Wave 2**.

## Wave 2 target — demonstration scale

A long-term multimodal memory demo, in the direction of upstream M3-Agent
(ByteDance-Seed/m3-agent, Apache License 2.0 — credit stands in the README):

1. A small scripted interaction set: a sequence of short episodes, each an
   image (with OCR text/caption via the fleet's own pipeline) plus a spoken or
   typed note.
2. Each episode is written to an **episodic memory store** (plain files: what,
   when, what was seen/heard, source pointers) and distilled into **semantic
   notes** (facts the episodes support).
3. Later questions are answered from the memory store with the RAG-ANYTHING
   retrieval core — answers cite the episode they rest on, so memory can be
   checked, not just trusted.

## Evidence required before any status change

- A recorded run: episodes ingested, memory files produced, then questions
  asked whose answers require remembering earlier episodes — with the cited
  episodes verified correct by hand.
- README status changes only to what the run proves, labelled
  **"Demonstration — small scale"**.

## Honest ceilings

- This is a file-based memory demonstration at small scale — not the
  upstream's real-time multimodal system, and it will never claim to be.
- "Memory" here means stored, retrievable episode records — no learning or
  training is claimed.

*Plan written Dec 15, 2026. Status remains: foundation — not yet built.*

## True results — December 15, 2026

Built and run locally on December 15, 2026. Full record:
`docs/DEMO-RESULTS.md`.

- **Episodic store:** `episodes.jsonl`, 16 original fictional
  episodes of a guardian companion's weeks (2026-10-05 to
  2026-11-18), each with date, people, place and text note; 5 carry
  an image caption and 3 an audio transcript, both stored text
  descriptions. Plain lines, readable and editable by hand.
- **Recall:** TF-IDF word matching over the stored episodes (Wave 1
  RAG-ANYTHING pattern, our own code), answers quoted word for word
  with episode id + date citations. Person and date-range filters,
  a timeline listing, and an `add` command that appends to the plain
  file are included.
- **Evidence run:** `python3 run_demo.py --write` — **10/10 checks
  passed**: 9 recall questions with expected top citation and
  expected words (including one answerable only from an
  image-caption field, one only from an audio-transcript field, and
  one not-in-memory question answered honestly), plus 1
  add-then-recall persistence check on a temporary copy.
- **Status now:** Demonstration — small scale, exactly as far as
  that run proves.
- **Honest differences from the plan above:** captions are stored
  text written for the sample, not produced by an OCR/vision
  pipeline in this edition; and "semantic notes" are, at this scale,
  the `summary` command's plain counting of people, places and
  dates — no inference and no learning is claimed. "Memory" here
  means stored, retrievable episode records.
