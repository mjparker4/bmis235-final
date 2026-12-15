# Study Time Estimator

BMIS 235 final project by Matthew Parker.

**Live site:** https://bmis235-final.mparker13.workers.dev
**Presentation:** https://bmis235-final.mparker13.workers.dev/presentation.html

## The problem

During finals week, it's hard to know how long to study for each test, so study time doesn't get split well between classes. The full problem statement is at the top of the home page.

## What it does

Add each class you're studying for, quiz yourself on your own notes, and the site estimates how much study time each class still needs. It then builds a day-by-day plan that splits your time between exams.

### Classes and notes
- Add a card for each class with its name and exam date.
- Upload slides or notes as **.pdf**, **.pptx**, **.txt**, or a **photo/screenshot**, or paste the text. A second upload adds to the class's notes instead of replacing them.
- Pages or slides that are only images are scanned for text (OCR) right in the browser. The scanner downloads once (about 7 MB) the first time it's needed.
- Reads common note formats: `Term: definition`, `Term = definition`, `Term - definition`, `Term (definition)`, "Term means …", a term on one line with its definition on the next, numbered and lettered lists, arrows, and PowerPoint tables. Slide headings like "Chapter 4 - …" are skipped.
- **Check topics** lists every topic the site found. Fix a term or definition, remove junk, add a missing topic, or restore removed ones.

### Quizzes
- **Multiple choice** or **Matching** (match terms to definitions, a few at a time).
- Fill-in-the-blank questions blank out the key idea, and the wrong answer choices are other key ideas from the same notes.
- **Quiz me on what I missed** retakes only the topics you got wrong.
- **Exit quiz** at any time; answers already given still count.

### Results and estimates
- Estimated study time left, a "concepts you know" bar, and a "study these first" list.
- Progress over time for each class, so you can see your time left going down across retakes.
- Default estimate: **15 minutes** to learn a topic you missed and **2 minutes** to review one you know. Both can be changed under *Estimate settings*.

### Today and the finals plan
- **Today** box at the top: today's topics for each class, checked off automatically when you get them right, plus a **Quiz me on today's topics** button.
- **Finals plan**: total time left, how it splits between classes, and a day-by-day schedule. Each class finishes before its exam, with a review the day before.
- **Max hours per day** (default 3) and **days I can't study** (games, work, etc.). The plan works around both and warns you if something can't fit.
- **Spaced review**: topics you get right come back 2, then 4, then 7 days later.
- **Add to my calendar** downloads an `.ics` file with study sessions (default start 12:00 pm) and exam days. It opens in Apple Calendar or Outlook; for Google Calendar, use Settings → Import & export.

### Study timer
- Start, pause, resume, and stop a timer for each class. It shows how long you've actually studied compared with your first estimate.

## Privacy

There are no accounts and no AI calls. Notes, quiz results, timers, and settings are saved only in your own browser (`localStorage`), so they stay on your device. Clearing your browser data clears them.

## How it's built

- Plain HTML, CSS, and JavaScript in two files: `index.html` (the site) and `presentation.html` (the presentation slides). No build step.
- Libraries loaded from public CDNs: [pdf.js](https://mozilla.github.io/pdf.js/) for PDFs, [JSZip](https://stuk.github.io/jszip/) for PowerPoint files, and [Tesseract.js](https://tesseract.projectnaptha.com/) for scanning images (loaded only when needed).
- Hosted on Cloudflare Workers & Pages, connected to this repo. Every push to `main` redeploys the live site automatically.
- Built with help from Claude (AI) as part of the BMIS 235 final project.

## Known limits

- Scanned images can have small mistakes, especially with small fonts, diagrams, or handwriting. Use **Check topics** to fix them.
- Old `.ppt` files can't be read; save them as `.pptx` or PDF first.
- A study timer left running keeps counting until you stop it.
- For an exam far away, the plan front-loads new material into the first days, with spaced reviews after.
