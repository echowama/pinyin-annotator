# Pinyin Annotator: Design Document

Version 0.1 · December 2026

## 1. Purpose

A tool that adds pinyin to a chosen share of the characters in a Chinese text, so that a learner (typically a child) can read material they enjoy. Characters are chosen by two criteria: how much they matter for understanding the text, and how hard they are in themselves. Understanding takes priority. Names, places and idioms can be colour-marked. The result can be exported as an EPUB.

## 2. Users

- **Parents and teachers** prepare material on a computer. They need batch processing and fine control.
- **Children** read what interests them, probably on a phone. They need a comfortable reader, offline use and reading progress.

Stage 1 serves the first group on the web. The second group comes later as a separate, lightweight shell over the same engine.

## 3. Stages

1. **Web app, fully in the browser.** Text and EPUB input, percentage and priority settings, colour marks, EPUB export.
2. **Backend services.** Web page fetching and photo OCR.
3. **Enhancements and mobile.** Language-model assistance for names and meaning; an Android shell (Capacitor, or a native reader).

## 4. Architecture

Frontend and backend are separate and meet only at an API contract (OpenAPI), so each can be built, tested and replaced independently.

- **Frontend:** input panel, preview with manual correction, statistics, export.
- **Core engine:** a UI-independent library that does segmentation, scoring, selection and pinyin. It runs in the browser and, when needed, in the backend. It is written once.
- **Backend (stages 2-3):** page fetching (browsers cannot fetch most sites directly, and some block bots), OCR, optional language-model analysis.

Stage 1 needs no backend. Book content stays on the user's device.

## 5. Core engine pipeline

1. **Normalise** punctuation and whitespace without touching any Chinese character.
2. **Segment** into words, then take each character's reading within its word. This is what makes polyphonic characters correct (调解 tiáo jiě versus 调查 diào chá).
3. **Detect special spans:** personal names, place names, idioms.
4. **Score** each character for meaning and for difficulty.
5. **Select** characters up to the requested percentage.
6. **Output** a structured annotation result: for each character, its reading, category, both scores and the reason it was or was not selected. Preview, EPUB and any future reader all render from this one result.

## 6. Scoring

**Meaning score (0 to 1)** asks: if this character is left unmarked, how likely is the reader to misunderstand or stall?

| Signal | Weight |
| --- | --- |
| Part of a personal or place name | high |
| Part of an idiom | high |
| Polyphonic character read in its non-default way | high |
| Repeated content word (key term) | medium |
| Classical or technical word | medium |
| Ordinary word | low |

**Difficulty score (0 to 1)** asks: how hard is the character in itself?

- Frequency rank, on a log scale (main factor)
- Membership in common-character lists or grade levels
- Stroke count (small weight)
- A "known characters" list per learner; known characters get difficulty 0

**Combined score** = meaning weight × meaning score + difficulty weight × difficulty score. Default weights are 0.65 and 0.35, adjustable by the user. The weight only affects ordering, that is, which characters are marked first.

## 7. Selection

1. Budget = percentage × base. The base is either the number of distinct characters or the total number of character occurrences (a switch; default is distinct characters).
2. Rank by combined score and take characters until the budget is used. Ties go to the more frequent character, then to the earlier one.
3. A small spacing penalty keeps annotations spread evenly instead of clustered.
4. If part of a name, place or idiom is selected, the whole span is annotated.
5. Manual edits in the preview always override automatic choices.

## 8. Inputs and outputs

| Input | Handling | Stage |
| --- | --- | --- |
| Pasted text | Direct | 1 |
| EPUB | Unzipped locally, text extracted per chapter | 1 |
| Web page | Fetched by the backend; fallback is to paste the text | 2 |
| Photo | OCR, then the user proofreads before annotating | 2 |

Outputs: preview, EPUB with ruby markup, later HTML and print-ready PDF.

## 9. Colour marks

Names, places and idioms each get a colour and a different underline style, so the distinction does not depend on colour alone. Detection starts with word lists, transliteration-character patterns and suffix rules, and is correctable by hand. Language-model detection is a stage 3 upgrade.

## 10. Technology choices

- **TypeScript** for the core engine, frontend and (later) backend, so one codebase serves all layers.
- **Web first, as a PWA.** Pinyin above characters (ruby) is natively supported by browsers, which is the product's central rendering need. Native Android text controls handle ruby poorly, so even a native Android reader would likely use a web view for the text.
- **Capacitor** to wrap the web app for Android when needed.
- **Python microservice** only for optional heavy NLP in stage 3, behind the same API.
- Flutter was rejected because ruby rendering would have to be hand-built. Kotlin was deferred because it makes the web-first path harder.

A single stack that is best everywhere does not exist. What can be shared is the part that is hardest and most valuable: the engine, the data formats, the API contract and the tests. The shells differ per platform.

## 11. Development process

- **Test first for deterministic parts:** segmentation, polyphone readings, selection by percentage, EPUB read/write.
- **Evaluation sets for judgement parts:** a hand-annotated corpus; each rule change reports missed and wrongly marked characters.
- **Invariants as automatic checks:** removing all pinyin and colour must reproduce the source text exactly; the actual percentage must be close to the requested one; every EPUB must pass a standard validator.
- **Use feeds testing:** every manual correction in the preview can be exported as a new test case.
- **Small loops:** one small feature, use it, record problems, turn them into tests, fix. Short decision records explain why choices were made.
- Test cases are stored as language-neutral JSON, so the engine could be rewritten in another language and still be checked against the same cases.

## 12. Risks and open questions

- Name and place detection will be imperfect, especially for translated names.
- Word and idiom lists need clear licences.
- Initial weights are judgement-based and must be tuned from real use.
- Keyword detection by repetition is crude.
- Open: should the percentage count distinct characters or occurrences? (Default: distinct, with a switch.)
- Open: Android as web wrapper, or a native reader for children?

## 13. Version 0.1 scope

Text and EPUB input; percentage and meaning/difficulty sliders; distinct/occurrence switch; colour marks for names, places, idioms; click to add or remove a pinyin; statistics; EPUB export. Known limits: the frequency table is approximate, the word lists are small, and exported EPUBs are rebuilt from extracted text rather than preserving the original structure.
