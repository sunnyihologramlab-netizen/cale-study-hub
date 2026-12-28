# CALE Study Hub

Static study materials for the California Acupuncture Licensing Exam (CALE), published with GitHub Pages.

- `/` — launcher with links to the three materials below
- `/notes/` — memorization notes app (topics, flashcards, question bank, mock exams, daily plan)
- `/schedule/` — 77-day study schedule with 5 tabs (daily tasks, weekly check, mapping, case studies, exam-blueprint cross-check)
- `/guide/` — "관통 훈련법" PDF viewer (4 pages) and download

Everything is plain HTML/CSS/JS with no backend. Study progress and checklists are stored only in the browser's `localStorage`. The recorded audio files are not included in this repository; the notes app falls back to the device's speech synthesis voice.

This is a public repository. Only study material with no personal data is published here.

## Publishing

GitHub Pages is served from the `gh-pages` branch at `/` (kept identical to `main`). After changing files on `main`, update both branches:

    git push origin main && git push origin main:gh-pages

Live site: https://sunnyihologramlab-netizen.github.io/cale-study-hub/
