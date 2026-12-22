# BRAIN BOOST — Web Demo

A responsive, premium dark-and-gold browser prototype for a brain-training game.

## Run it
1. Extract the ZIP.
2. Open `index.html` in Chrome, or upload the folder to Netlify / Vercel.
3. Internet is needed for the sample MP4 and Google font. The rest of the interface runs in the browser.

## Included in this prototype
- Dashboard with points, rounds and accuracy.
- Real-world video observation challenge (sample CC0 flower video).
- Three recall questions with answer feedback and points.
- City / State / India / World leaderboard views (clearly marked sample data).
- Local progress history saved in browser localStorage.
- Responsive desktop and mobile layout.

## Important prototype limits
- The leaderboard is illustrative and is NOT a live multi-user ranking.
- Progress is stored only in the current browser/device. It is not an account or cloud sync.
- Only one sample video challenge is wired up. Add each new clip with its own reviewed questions and rights/attribution record.
- Brain Points and accuracy are game metrics, not an IQ score. Do not market them as measured IQ or guaranteed IQ improvement.

## Recommended production architecture
Frontend: React + TypeScript + Vite (or Next.js), responsive UI, accessible video player.
Backend: Node.js/NestJS or Fastify API.
Database: PostgreSQL for users, attempts, challenge metadata, score events and leaderboard snapshots.
Cache/ranking: Redis sorted sets for fast city/state/country/global leaderboard reads.
Media: object storage + CDN; store video source, licence, attribution, duration, question set and difficulty metadata.
Auth: verified email/phone with age-appropriate privacy controls; do not expose personal contact details.
Anti-cheat: server-authoritative scoring, signed challenge sessions, rate limits, replay detection and score anomaly checks.
Analytics: accuracy, response time and task-specific progress; avoid presenting a composite as IQ.

### Suggested API
- POST /api/v1/auth/register
- POST /api/v1/auth/login
- GET /api/v1/challenges/today
- GET /api/v1/challenges/:id
- POST /api/v1/challenges/:id/attempts
- GET /api/v1/leaderboards?scope=city&city=Jaipur
- GET /api/v1/me/progress
- GET /api/v1/health

### Suggested data entities
User(id, display_name, city_code, state_code, country_code, created_at)
Challenge(id, title, media_url, media_license, category, difficulty, duration_seconds, active)
Question(id, challenge_id, prompt, options_json, correct_option, explanation)
Attempt(id, user_id, challenge_id, score, accuracy, duration_ms, created_at)
ScoreEvent(id, user_id, attempt_id, points, created_at)
LeaderboardSnapshot(scope, region_code, user_id, points, rank, period, generated_at)

Before launch, use properly licensed videos, verify all questions against each clip, add moderation/reporting, privacy policy, terms, and real backend tests.
