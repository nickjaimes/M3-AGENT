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
