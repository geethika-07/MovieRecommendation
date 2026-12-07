# 🎬 Blastoise – The Binge Optimizer

> Optimize your free time. Watch smarter, not longer.

Blastoise is a movie, TV and anime recommendation app that answers one question: **"What should I watch with the time I have right now?"**

Tell it how much free time you have and what mood you're in. It scores everything in your personal collection, ranks the best matches with Google Gemini, and builds a viewing session that fits your time, with a short AI explanation of why each pick works.

*(This repository is a copy of the DBMS course project, published here as **MovieRecommendation**.)*

---

## ✨ Features

| Feature | What it does |
|---|---|
| 🧠 **Binge Optimizer** | Picks the best titles from your collection for your available time and mood, using a scoring algorithm plus Gemini AI re-ranking |
| 📚 **Collections** | Save movies, TV shows and anime into custom lists and track each as *unwatched*, *watching* or *completed* |
| 🏆 **Tier Lists** | Drag-and-drop ranking into S / A / B / C / D tiers; your rankings feed back into the optimizer |
| 🔍 **Search** | Look up any title through the OMDB API and add it to a collection |
| 🤖 **AI Critic Consensus** | Gemini generates a review summary and sentiment score for each title, in the background |
| 👤 **Profiles & Friends** | Public profiles, avatars, friend requests and privacy settings |
| 🔐 **Authentication** | Register / login with hashed passwords and JWT sessions |

---

## 🧠 How the Binge Optimizer Works

When you request a session, the backend runs two phases.

### Phase 1: Heuristic scoring

Every unique title in your collections gets a score of up to roughly 125 points:

| Signal | Max points | How it's calculated |
|---|---|---|
| Duration fit | 25 | Movie fits your time: +25. Up to 25% over: +10. Longer: 0. TV/anime: +15 |
| Mood match | 30 | The mood maps to a set of genres (e.g. *intense* → action, thriller, crime, war). +10 per matching genre |
| Genre filter | 20 | +20 if the title has the genre you explicitly picked |
| Your tier list | 25 | S=5, A=4, B=3, C=2, D=1, multiplied by 5 |
| IMDb rating | 15 | `(rating / 10) × 15` |
| AI critic sentiment | 10 | `(sentimentScore / 10) × 10` |

Titles are never hard-excluded. Poor fits just sink to the bottom. The top 10 move on.

### Phase 2: Gemini re-ranking

The top 10 candidates, with their scores, tiers and runtimes, are sent to **Gemini 2.0 Flash**, which returns JSON containing:

- `rankedTitles`: the final order
- `blurbs`: a one-sentence reason each title suits your mood
- `sessionNote`: a summary of the session's overall vibe

Each session is saved to the `BingeSession` table so you can revisit it.

---

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| Frontend | React 18, Vite, React Router, dnd-kit (drag & drop), GSAP, Anime.js |
| Backend | Node.js, Express 5 |
| Database | SQLite via Prisma ORM |
| Auth | JWT, bcryptjs |
| AI | Google Gemini 2.0 Flash |
| External data | OMDB API |
| Deployment | Vercel (frontend config included) |

---

## 📁 Project Structure

```
.
├── assets/                  # Team photos
├── Readme/                  # In-depth docs per feature
│   ├── authentication.md
│   ├── binge-optimizer.md
│   ├── collections.md
│   ├── database.md
│   └── tierlist.md
├── er.mermaid               # Entity-relationship diagram
├── backend/
│   ├── prisma/              # schema.prisma + SQLite database
│   ├── database/schema.sql  # Raw SQL schema
│   └── src/
│       ├── controllers/     # auth, binge, collection, media, tierlist, user
│       ├── routes/
│       ├── services/        # bingeService, geminiService, mediaService
│       ├── middleware/      # JWT auth (protect / optionalProtect)
│       └── server.js
└── frontend/
    └── src/
        ├── pages/           # Dashboard, Collection, TierList, Search, Profile, ...
        ├── components/      # Navbar, Footer, Cursor
        ├── context/         # AuthContext
        ├── hooks/           # useFetchMedia
        └── services/        # OMDB client
```

---

## 🚀 Getting Started

### Prerequisites

- [Node.js](https://nodejs.org/) v18 or newer
- A free [OMDB API key](https://www.omdbapi.com/apikey.aspx)
- A free [Google Gemini API key](https://aistudio.google.com/app/apikey)

### 1. Clone the repository

```bash
git clone https://github.com/geethika-07/MovieRecommendation.git
cd MovieRecommendation
```

### 2. Set up the backend

```bash
cd backend
npm install
cp .env.example .env        # Windows PowerShell: Copy-Item .env.example .env
```

Open `backend/.env` and set at least:

```env
PORT=5000
DATABASE_URL="file:./dev.db"
JWT_SECRET="a-long-random-string"
OMDB_API_KEY="your_omdb_key"
GEMINI_API_KEY="your_gemini_key"
FRONTEND_URL="http://localhost:5173"
```

Create the database and start the server:

```bash
npx prisma generate
npx prisma db push
npm run dev
```

The API runs at **http://localhost:5000**.

### 3. Set up the frontend

In a **new terminal**:

```bash
cd frontend
npm install
```

Create `frontend/.env`:

```env
VITE_API_URL=http://localhost:5000/api
VITE_OMDB_API_KEY=your_omdb_key
```

```bash
npm run dev
```

The app runs at **http://localhost:5173**.

---

## 🔌 API Overview

All routes are prefixed with `/api`. 🔒 means a `Authorization: Bearer <token>` header is required.

| Area | Endpoints |
|---|---|
| **Auth** | `POST /auth/register`, `POST /auth/login`, `GET /auth/me` 🔒 |
| **Binge** | `POST /binge` 🔒, `GET /binge` 🔒, `GET /binge/:id` 🔒 |
| **Media** | `GET /media/:imdbId`, `GET /media/:imdbId/ai-summary`, `POST /media/:imdbId/collect` 🔒 |
| **Collections** | `GET /collections` 🔒, `POST /collections` 🔒, `PATCH /collections/:id` 🔒, `POST /collections/:id/items` 🔒, `PATCH /collections/:id/items/:mediaId/status` 🔒, `DELETE /collections/:id/items/:mediaId` 🔒 |
| **Tier lists** | `GET /tierlists` 🔒, `POST /tierlists` 🔒, `GET/PATCH/DELETE /tierlists/:id` 🔒, `PUT /tierlists/:id/items` 🔒 |
| **Users** | `GET/PATCH /users/me` 🔒, `POST /users/me/avatar` 🔒, `POST /users/me/password` 🔒, `GET /users/search`, `GET /users/:userId` |
| **Friends** | `GET /users/friends/list` 🔒, `POST /users/friends/request` 🔒, `POST /users/friends/respond` 🔒, `DELETE /users/friends/:friendId` 🔒 |

---

## 🗄️ Database

SQLite managed through Prisma. Main entities:

- **User**, **UserPreference**, **UserFriendship**, **UserAvatar**
- **Media**, **Genre**, **Review**, **AIReviewSummary**, **MediaEmbedding**
- **Collection**, **CollectionItem**, **UserMediaStatus**
- **TierList**, **TierListItem**
- **BingeSession**

The schema follows 3NF. Movie data lives only in `Media`, and collections and tier lists reference it by ID. See [`Readme/database.md`](Readme/database.md) for the normalization notes and [`er.mermaid`](er.mermaid) for the ER diagram.

**Browse or edit data:**

```bash
cd backend
npx prisma studio
```

**Run raw SQL:**

```bash
sqlite3 prisma/dev.db
```

---

## 💡 Design Highlights

- **Database-first caching:** a title is fetched from OMDB once, then served from the local database for every later user.
- **Non-blocking AI:** adding a movie returns immediately; the Gemini review is generated in the background and the UI polls until it's ready.
- **Bulk-replace tier saves:** the frontend owns the drag-and-drop state, and the backend stores the full snapshot, which avoids ordering bugs.
- **Optional auth middleware:** public profiles work for guests and show more detail to logged-in users.


- **Archee Jaiswal**

Original project: [Aaryan-Degama/Blastoise](https://github.com/Aaryan-Degama/Blastoise)
