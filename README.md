# StudyForge

A small open-source, browser-local revision workspace for students. StudyForge runs entirely in a web browser with no account, API key, server, or third-party dependencies.

## Features

- Create, edit, delete and search flashcards by subject; review answers and record mastery.
- Generate multiple-choice quizzes from your own cards, with randomized questions, scoring and history.
- Track exam dates and countdowns.
- Schedule revision tasks with dates and durations; mark tasks complete.
- View dashboard progress and export your data as JSON.
- Responsive layout, keyboard-accessible controls, and editable example flashcards.

## Run locally

Open `dist/index.html` in a modern browser, or serve the directory with Python:

```sh
python3 -m http.server 8000 --directory dist
```

Visit http://localhost:8000. No installation or build step is required. Running through HTTP is recommended because browser storage behavior for local files varies.

## Tests

Run `node tests/smoke.cjs` with Node.js to exercise the app's core logic in a simulated DOM. No packages are required.

## Data and limitations

Data lives in the browser's localStorage for the current origin. It does not sync between browsers or devices. Clearing browser data removes saved progress; use Export my data to keep a JSON backup. Import is not currently implemented. The sample questions are examples, not an exhaustive exam syllabus. Quizzes choose distractors from other card answers, so they are best used with coherent subject decks. StudyForge does not use a live AI model.

## Publish to GitHub

1. Create a new public repository named `studyforge` on GitHub. Leave it empty (do not initialize it with a README or license).
2. Extract this source archive and open a terminal in the extracted project's root.
3. Run these commands, substituting your own GitHub username:

```sh
git init
git add .
git commit -m "Initial StudyForge release"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/studyforge.git
git push -u origin main
```

Alternatively, upload the README, LICENSE, .github directory, and dist directory through GitHub's Add file interface. To publish a GitHub Pages demo, open Settings → Pages, choose GitHub Actions as the source, and allow the included Pages workflow to run. You can also run the workflow manually in Actions.

Only describe actual features and contributions when applying to third-party open-source programs. A public repository does not guarantee program eligibility.

## Contributing

Bug reports and feature suggestions are welcome. Open an issue or a pull request describing what changed and how it was tested. This is an independent project with no claimed affiliation with any AI provider.

## License

MIT. See LICENSE.
