# EFE Exam Master

Open dist/index.html directly in a web browser. The self-contained file works offline and needs no installation or paid services.

All 66 supplied questions retain their original numbering, wording, options and unit classifications. Correct answer IDs remain stable when options shuffle. The key is independently solved, not an officially published college answer key.

Features: learn and practice modes, 66-question mocks, unit examinations, random tests, timed challenges, wrong-answer revision, flashcards, bookmarks, searchable original bank, results and answer review, analytics, badges, theme settings, timer autosubmit, saved attempts, JSON backups and print reports.

Progress is local to each browser/device. Export it from Settings to keep a backup. An unfinished timed examination continues counting down while closed.

Source: template.html. Build: node build.cjs. Validate: node test.cjs. Output: dist/index.html. No npm dependencies are required.

Verification: 16 automated checks cover bank validation, required score cases, randomisation, stable option order, answer changes, clearing responses, timer expiry, persistence, wrong revision and page rendering. Browser preview infrastructure was unavailable; visual desktop/mobile verification remains unperformed.
