# SIP-IP Quiz

Timed quiz application for SIP-IP.

## Run locally

1. Install Node.js 18 or newer.
2. Create a PostgreSQL database and copy `.env.example` to `.env`.
3. Set `DATABASE_URL` and replace `ADMIN_SECRET` with a long random value.
   Set `QUIZ_ID` to the event identifier (this release defaults to `quiz-2`).
4. Run `npm ci`.
5. Run `npm start`, then open `http://localhost:5000`.

The server applies `db/schema.sql`, seeds an empty database from `questions.json`,
and serves the quiz page and its assets. The answer key is not served as a public
static directory. Leaderboards are isolated by `QUIZ_ID` and show one score per
participant for that quiz, never a sum across quizzes. Existing attempts are
backfilled into `quiz-1` before new quiz attempts are recorded.
