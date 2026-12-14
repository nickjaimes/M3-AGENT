# Demo Results — M3-AGENT

Real run of `python3 run_demo.py --write` on December 15, 2026, on the founder's machine, pure Python standard library. The sample episodes are original and fictional, written for this demo.

- Episodes in the shipped `episodes.jsonl`: **16** (2026-10-05 to 2026-11-18)
- Episodes carrying an image caption (stored text): **5**
- Episodes carrying an audio transcript (stored text): **3**
- Checks passed: **10/10** (9 recall questions + 1 add-then-recall persistence check)

| # | Question | Expected | Got | Score | Result | What it proves |
|---|----------|----------|-----|-------|--------|----------------|
| 1 | Where did we stack the sandbags, and how many were there? | E01 | E01 | 0.130 | PASS | plain text-note recall with citation |
| 2 | What did the photo show about Mara's medicine box? | E02 | E02 | 0.345 | PASS | answerable only from the image-caption field |
| 3 | What did Jun say about the generator fuel? | E06 | E06 | 0.363 | PASS | answerable only from the audio-transcript field |
| 4 | How long did the evacuation route walk to the hill shrine take? | E04 | E04 | 0.379 | PASS | recall across weeks of episodes |
| 5 | What did we cook for the volunteers after the clean-up? | E07 | E07 | 0.366 | PASS | text-note recall, different people and place |
| 6 | What is the radio drill call sign for the hall team? | E12 | E12 | 0.554 | PASS | specific fact recall with citation |
| 7 | What is the name of Mara's cat that hid during the thunder? | E05 | E05 | 0.468 | PASS | long-term recall of an early episode |
| 8 | Who did Mara want to send a postcard to? | E14 | E14 | 0.193 | PASS | late-episode recall, same person as early episodes |
| 9 | What flavour was the submarine captain's birthday cake? | — (none) | — (none) | 0.000 | PASS | not in memory: must say so, not guess |
| 10 | [add-then-recall] Where did we test the brass compass? | E17 | E17 | 0.319 | PASS | add appends to the plain file; a fresh load recalls it |

## Sample answers, exactly as printed

```
Question: What did the photo show about Mara's medicine box?

Best match — episode E02 · 2026-10-07 · Mara Santos home · people: Mara Santos (score 0.345)
  Note: "Visited Mara in the afternoon, checked her torch batteries, and shared barley tea while she talked about the coming cold season."
  Image caption (stored text): "Photo caption: Mara's medicine box with a turquoise lid sits beside her morning pills on the kitchen table."
  Matched in: text note, people, place, image caption (stored text).
  Citation: [E02 · 2026-10-07]

Other possible matches:
  - [E05 · 2026-10-15] Mara Santos home (score 0.194)
  - [E14 · 2026-11-13] Mara Santos home (score 0.158)
```

```
Question: What did Jun say about the generator fuel?

Best match — episode E06 · 2026-10-18 · Supply Shed · people: Jun Park (score 0.363)
  Note: "Jun locked the supply shed and left a voice note about supplies before cycling home."
  Audio transcript (stored text): "Jun said: for the generator fuel, keep two litres of petrol in the red can, and never mix kerosene into it."
  Matched in: text note, people, audio transcript (stored text).
  Citation: [E06 · 2026-10-18]
```

```
Question: What flavour was the submarine captain's birthday cake?

Not in memory: no stored episode matches that question well enough, so I will not guess. (16 episodes were searched.)
```

## Honest reading of these numbers

Recall is TF-IDF word matching over stored notes, and answers quote the stored episode with its citation. No learning, no training and no language model is involved. Captions and transcripts are stored text descriptions; no vision or speech model ran. A question whose words do not appear in any episode is answered "Not in memory" rather than guessed.
