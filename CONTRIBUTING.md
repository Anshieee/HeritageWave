# Contributing to HeritageWeave

Thanks for helping! New contributors are welcome, including people making their first open source contribution.

## Pick a task

Start with an open [good first issue](https://github.com/aaryankasaudhan91-dev/HeritageWave/labels/good%20first%20issue). Comment on it before you begin, so two people don't do the same work. For anything not listed, open an issue first and describe the change.

## Set up

Fork the repository, clone your fork and make a branch:

```bash
git clone https://github.com/<your-username>/HeritageWave.git
cd HeritageWave
git switch -c fix/short-description
```

You need Node.js 20.19 or newer, MongoDB, a [Gemini API key](https://aistudio.google.com/apikey) and a free Firebase project. The [README](README.md#-getting-started) lists the values for `backend/.env` and `frontend/.env`.

```bash
cd backend
npm install
node server.js
```

In a second terminal:

```bash
cd frontend
npm install
npm run dev
```

The website runs at http://localhost:5173 and the API at http://localhost:5000.

## Check your change

There are no automated tests yet. Run `npm run build` in `frontend`, then try your change in the browser and describe what you did in the pull request.

## Open a pull request

- Send it to the `main` branch and write `Fixes #<issue number>` in the description.
- Say what changed and which checks you ran.
- Add before and after screenshots if the change is visible.
- Keep it to one issue. Small pull requests are easier to review.
- Never commit passwords, API keys or `.env` files.

Stuck? Ask on the issue. Contributions are released under the project's [license](LICENSE).
