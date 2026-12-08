# Sanskrit Grammar — Work File for Claude Code

Repository: github.com/classroomsolar/Sanskrit-Grammar

## GOAL

Read the grammar books in this repository carefully, in batches, and build from them:
1. A rule register: every Pāṇini sūtra, plus how later grammarians changed, expanded, or made exceptions to it.
2. A grammar pack and short skills that Claude can later use on every scripture without re-reading the books.
3. A record of checks against Sanskrit grammar websites.

Accuracy matters more than speed. Do each thing once.

## RULES (READ FIRST)

1. Read this whole file once. After that, work from `progress/PROGRESS.md`.
2. Work in batches. After each batch: update PROGRESS, commit, push to the working branch, and STOP. Wait for the user to say "continue".
3. No rework. Never rewrite a finished file. Make small corrections only and log them in `progress/CORRECTIONS.md`.
4. Never invent. If a rule, sūtra number, page, author, or date is not clearly in a source, write UNKNOWN and add it to `progress/OPEN_QUESTIONS.md`. Anything from memory is tagged `[Contextual — not in repository]`.
5. Copy Devanāgarī exactly. If a character is unclear, look at the page image; if still unclear, log it in `progress/ERRORS.md`.
6. Write rules in your own plain words. Quote only the sūtra itself and short phrases.
7. Keep "what the book says" apart from "what I conclude" (mark conclusions `[Claude's reading]`).
8. Give a source for every fact: file name and page (website: URL and date).
9. Where books disagree, record both views in `progress/CONFLICTS.md`. Never choose silently.
10. If unsure, stop and ask one clear question.

## WHAT IS IN THIS REPOSITORY (SEEN ON 3 DECEMBER 2026; VERIFY FIRST)

- Folders: `AshtadhyayiBhashyaCollection` (Mahābhāṣya vols I–VI, Kāśikā-Padamañjarī, Dayananda's bhāṣya, Prathamavṛtti 1–8, topic books 036–047, Aṣṭādhyāyī sūtra texts including a small `aShTAdhyAyI.pdf`), `Mahabhashya`, `Siddhant Kaumudi`, `Laghusiddhanta Kaumudi`, `Vakyapadiya`, `Vachaspatyam`, `AmaraKosha`.
- Root PDFs: Apte dictionary, Brihad Dhatu Kusumakara, Shabda Kalpadruma, Yaska's Nirukta, Navin and Brihad Anuvad Chandrika, Abhijnanashakuntalam, Bhavartha Dipika.
- Seven files show only 134 bytes in the GitHub listing (Mahābhāṣya I, Kāśikā-Padamañjarī, Vākyapadīya Kāṇḍa I, Vācaspatyam vol. 1, Apte, Śabdakalpadruma, Nirukta). The user can see these books on GitHub, so they are stored with Git LFS and are not missing. Check whether you can fetch the real files. If you cannot, list them and tell the user; do not treat them as absent.
- Bhavartha Dipika is Shridhara Svami's commentary on the Bhāgavata. It belongs to the Bhagavatam project. Do not extract grammar from it.
- Navin Anuvad Chandrika and Brihad Anuvad Chandrika are at the repository root (the two Chakradhar Hans Nautiyal PDFs). The README says the Aṣṭādhyāyī collection includes the Dhātupāṭha; find it in Step 1.
- Not found so far: a metre (Chandas) text, Monier-Williams, and a Dhāturūpanandinī file. Record these as GAPS unless Step 1 finds them.
- Files named `_text.pdf` may have a text layer, but Sanskrit text layers are often poor. Test each file.

## STEPS (DO ONE STEP, THEN STOP)

### Step 1 — Inventory
1. Create folders `progress/`, `register/`, `GRAMMAR_PACK/`, `.claude/skills/`, `tools/`, `_text_cache/` (add `_text_cache/` to `.gitignore`).
2. Extract text from each PDF once into `_text_cache/<book>/page_NNNN.txt` with a small script. Test three pages per book (early, middle, late). Grade: A clean, B readable with errors, C unusable. Ask the user before doing OCR on grade C.
3. Write `progress/INVENTORY.md`: one row per file with what it is (author, work, year if printed), language, text grade, role (backbone, commentary, topic book, dictionary, translation manual, other project), and the planned step.
4. List the GAPS and write a batch plan with an honest estimate of the number of batches. STOP for approval.

### Step 2 — Pāṇini sūtra register (one pāda per batch, 32 batches)
Use `aShTAdhyAyI.pdf` and the Chaukhamba 1950 sūtra text as the backbone. Compare them for numbering and wording and log differences. For each pāda write `register/panini/<adhyāya>-<pāda>.md`, one record per sūtra:
```
### P a.p.s  <sūtra in Devanāgarī>
IAST | Type (saṃjñā/paribhāṣā/vidhi/niṣedha/atideśa/adhikāra) | Anuvṛtti carried in
Plain statement | Examples | Exceptions and related sūtras
Source (file, page) | Confidence tag | Web check: none, or site + URL + date + result
```
After each batch: re-check 10 random records against the page image, check that sūtra numbers run in order, and give the user at most 5 records to spot-check, most doubtful first.

### Step 3 — History of rules
Order: Kātyāyana and Patañjali (Mahābhāṣya vols I–VI and the two files in `Mahabhashya/`), Kāśikā with Padamañjarī, Siddhānta Kaumudī, Laghu Siddhānta Kaumudī, Dayananda, Prathamavṛtti, the topic books 036–047. For each sūtra add a History block:
```
Pāṇini: ... | Kātyāyana: vārttika (page) | Patañjali: clarification (page) | Kāśikā: ... | Bhaṭṭoji/Varadarāja/others: changes (page)
Later changes: [Widely accepted] / [Disputed] / [Unclear], with the reason the book gives
```
Follow the order of authors as the books give it. Give a date only if a source in the repository states it. Mark a change `[Widely accepted]` only if the books or the checked websites say so. Write `register/history/<author>.md` for each grammarian listing what they changed. One work or adhyāya per batch.

### Step 4 — Website checks
Sites: ashtadhyayi.com, ashtadhyayi.github.io, sanskritlibrary.org (grammatical database), Sanskrit Heritage Site, Cologne dictionaries, Ambuda, Vidyut. If web access is blocked, tell the user and stop.
1. First, survey each site once and write `progress/WEB_SOURCES.md`.
2. Then verify, one pāda or topic per batch: all `[Disputed]` and `[Unclear]` rules, any sūtra numbered differently in two sources, and 10 random rules per pāda. Record site, URL, date, and result.
3. If a site disagrees with a repository book, keep both, mark `[Disputed]`, and log it. Never overwrite the book's reading.

### Step 5 — Supporting texts (one book per batch)
Write short topic files in `register/topics/`: dhātu and conjugation (Brihad Dhatu Kusumakara, topic book 042), nouns and cases, compounds, suffixes (topic books 038–040, Uṇādi 046, Gaṇapāṭha 045), sound and accent (036, 043), paribhāṣā (044), nirukta and etymology (Yaska 047), Vākyapadīya, the Anuvād Candrikā method (turn the Hindi-to-Sanskrit rules around so Sanskrit can be decoded into Hindi), Śākuntalam syntax examples. For the dictionaries (Amarakośa set, Apte, Vācaspatyam, Śabdakalpadruma, and Monier-Williams once added) do not extract entries. Write one `register/topics/lexicon-guide.md`: what each dictionary contains, how it is arranged (letter order, volume and page ranges, how to find a word in it), the order in which to search them, and how to cite a result (dictionary, volume, page). Then TEST the guide: pick 20 words (include 10 from the user) and look each one up using only the guide. Record in `register/topics/lexicon-test.md` where each word was found (dictionary, volume, page) or `NOT FOUND`. Fix the guide until the user approves the test.

### Step 6 — Grammar pack and skills
1. Write `tools/build_index.py` and show it to the user before running. It builds `GRAMMAR_PACK/INDEX.md` and `GRAMMAR_PACK/rules.jsonl` from the register. Do not build these by hand.
2. `GRAMMAR_PACK/` must hold the index, the rule data, the topic files, the history files, and the conflicts file, so the folder can be copied into any scripture repository.
3. Write these skills in `.claude/skills/<name>/SKILL.md` (about 150 lines each or fewer, with `name` and `description`): `sanskrit-verse-analysis-workflow` (the fixed order: padaccheda, sandhi-viccheda, parsing each word, sūtras, anvaya, translation; how to cite rule IDs and tags), `sanskrit-sandhi`, `sanskrit-subanta-vibhakti`, `sanskrit-tinanta-dhatu`, `sanskrit-karaka-and-syntax`, `sanskrit-samasa`, `sanskrit-krt-taddhita-unadi`, `sanskrit-phonetics-accent`, `sanskrit-nirukti-etymology`, `sanskrit-lexicon-lookup` (for every word: search the dictionaries in the order given in the lexicon guide, cite dictionary, volume and page, and write NOT FOUND if it is not found; it must be used every time a word meaning is given), and `sanskrit-chandas` (a stub that says "no metre text in repository; tag results [Contextual]" until a metre text is added).
4. Each skill says which pack files to read (never the whole pack), the steps, the output format, and "if the pack does not answer it, say so and flag it; do not invent".
5. Test each skill once on a verse the user gives. Fix only with small edits.
6. Write `progress/FINAL_REPORT.md`: what is done, what is incomplete, weak points, and what to spot-check. Tell the user to copy `GRAMMAR_PACK/` and `.claude/skills/` into each scripture repository.

## DONE WHEN

All 32 pāda files have History blocks (or the missing ones are listed in OPEN_QUESTIONS), every conflict is logged, every `[Disputed]` rule has a web-check record, the index is built by script, the lexicon guide passed its test, and the skills are tested once.

## NEVER

Never rewrite finished files, continue past a batch without the user's go-ahead, copy long text from books or websites, present a guess as a rule, or delete any original book file.
