# Habit Garden 🌱

A habit tracker that rewards consistency with a **living virtual garden**.

Every check-in plants XP. Streaks unlock new species. Plants grow through stages. Landscapes change as you level up.

**Stack:** Next.js 15 (App Router) · PostgreSQL · Prisma · Tailwind CSS

---

## Why a garden?

Motivation fades when progress is invisible. Habit Garden turns abstract “I did the thing” into something you can *see*:

- A blank plot becomes a meadow
- Seedlings sway and grow into blooms
- Rare plants appear only after real commitment
- Themes shift (meadow → forest → desert → tropical) as your level rises

The garden is the scoreboard you actually care about.

---

## Features

| Feature | Details |
|--------|---------|
| **Daily tracking** | One-tap check-in / undo per habit |
| **Streaks** | Current + longest streak, 14-day heatmap |
| **XP & levels** | +5 XP per check-in, progressive level curve |
| **Plant unlocks** | 9 species from common sprout to legendary moonflower |
| **Growth stages** | 4 stages per plant (seedling → blooming) |
| **Themes** | Landscape unlocks at levels 3, 6, 10 |
| **Toast feedback** | Instant celebration on XP, unlocks, growth, level-ups |

---

## Quick start

### Option A — Docker (recommended)

```bash
cp .env.example .env
docker compose up --build
```

Open **http://localhost:3000**

PostgreSQL runs on `localhost:5432` (user/pass/db: `postgres` / `postgres` / `habit_garden`).

### Option B — Local

```bash
# Need Node 20+ and a running Postgres
cp .env.example .env
# Edit DATABASE_URL if needed

npm install
npx prisma db push
npx tsx prisma/seed.ts
npm run dev
```

---

## How progression works

```
Check in habit
    → +5 XP
    → maybe plant stage ++
    → maybe unlock new species (by total XP)
    → maybe level up
    → maybe unlock new theme
```

| Species | Unlock XP | Rarity |
|---------|-----------|--------|
| Green Sprout | 0 | common |
| Cheerful Daisy | 15 | common |
| Quiet Fern | 40 | common |
| Calm Lavender | 80 | uncommon |
| Resilient Rose | 130 | uncommon |
| Steady Bamboo | 200 | rare |
| Sakura Blossom | 300 | rare |
| Ancient Oak | 500 | legendary |
| Moonflower | 750 | legendary |

---

## Project structure

```
habit-garden/
├── app/
│   ├── api/
│   │   ├── habits/route.ts    # list / create / archive
│   │   ├── checkins/route.ts  # toggle check-in + rewards
│   │   └── garden/route.ts    # garden state + catalog
│   ├── page.tsx               # main UI
│   ├── layout.tsx
│   └── globals.css
├── components/
│   ├── GardenScene.tsx        # visual garden
│   ├── HabitCard.tsx
│   ├── ProgressBar.tsx
│   ├── PlantCatalog.tsx
│   ├── AddHabitForm.tsx
│   └── Toast.tsx
├── lib/
│   ├── db.ts                  # Prisma client + demo user
│   ├── plants.ts              # catalog, XP, themes
│   └── streaks.ts             # streak math
├── prisma/
│   ├── schema.prisma
│   └── seed.ts
├── docker-compose.yml
└── Dockerfile
```

---

## API (demo single-user)

| Method | Path | Purpose |
|--------|------|---------|
| GET | `/api/habits` | Habits + streaks + heatmap |
| POST | `/api/habits` | Create habit `{ title, icon?, color? }` |
| DELETE | `/api/habits?id=` | Archive habit |
| POST | `/api/checkins` | Toggle today `{ habitId }` |
| GET | `/api/garden` | Level, XP, plants, catalog |

Auth is intentionally minimal: a fixed `DEMO_USER_ID` is auto-provisioned so you can explore immediately. Swap in NextAuth / Clerk when you go multi-user.

---

## Extending

- **Multi-user** — replace `DEMO_USER_ID` with session user id
- **Reminders** — cron + email/push on missed streaks
- **Social** — share garden screenshots or visit friends’ plots
- **Custom plants** — add entries to `PLANT_CATALOG` in `lib/plants.ts`
- **Animations** — swap emoji sprites for SVG/Lottie per stage

---

## License

MIT
```