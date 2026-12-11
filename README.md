# SIP-IP Quiz

Timed quiz application for SIP-IP.

The quiz uses all 20 questions in the Finance Set D bank, with 30 seconds per
question and a 10-minute total attempt limit.

## Run locally

1. Install Node.js 18 or newer.
2. Create a PostgreSQL database and copy `.env.example` to `.env`.
3. Set `DATABASE_URL` and replace `ADMIN_SECRET` with a long random value.
   Set `QUIZ_ID` to the event identifier (this release defaults to `quiz-2`).
4. Run `npm ci`.
5. Run `npm start`, then open `http://localhost:5000`.

The quiz is scheduled to open on 11 December 2026 at 9:00 AM IST and close at
7:00 PM IST. The server enforces this window, and attempts started near closing
are automatically timed out at 7:00 PM. To change the schedule, set
`QUIZ_OPENS_AT` and `QUIZ_CLOSES_AT` to ISO timestamps with an explicit UTC
offset, for example `2026-12-11T09:00:00+05:30`.

The server applies `db/schema.sql`, seeds an empty database from `questions.json`,
and serves the quiz page and its assets. The answer key is not served as a public
static directory. Leaderboards are isolated by `QUIZ_ID` and show one score per
participant for that quiz, never a sum across quizzes. Historical attempts
submitted before a leaderboard reset stay in the attempt archive and are not
backfilled into the leaderboard.
