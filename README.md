<div align="center">

# 🏨 Hostel Vibe

**Pick your dorm by vibe, choose your exact bunk, book it**

![Next.js](https://img.shields.io/badge/Next.js-000000?logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS-06B6D4?logo=tailwindcss&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3FCF8E?logo=supabase&logoColor=white)
![License](https://img.shields.io/badge/license-MIT-blue)

</div>

A hostel booking app where travellers choose a dorm by its vibe, pick a bunk on a live bed map and reserve it.

## ✨ Features

- 🎭 **Vibe-based dorms**: browse rooms by style, such as Digital Nomads or Early Risers
- 🛏️ **Live bed map**: bed availability is loaded from Supabase, and booked bunks are marked as unavailable
- 🧾 **Checkout**: guests enter their name and an optional social handle; the booking is saved and the bed is marked as booked
- 📱 **Responsive UI** styled with Tailwind CSS

## 🧩 How it works

```mermaid
flowchart LR
    A["/ (home)<br/>choose a vibe"] --> B["/map<br/>pick a bunk"]
    B --> C["/checkout<br/>enter details"]
    B -- "select beds" --> DB[(Supabase)]
    C -- "insert booking" --> DB
    C -- "update bed status" --> DB
```

```mermaid
erDiagram
    BEDS ||--o{ BOOKINGS : "is booked by"
    BEDS {
        int id PK
        text status
    }
    BOOKINGS {
        int bed_id FK
        text guest_name
        text social_handle
        text superpower
    }
```

## 🚀 Getting started

**Prerequisites:** Node.js 18.18 or newer and a free [Supabase](https://supabase.com) project.

**1. Install**

```bash
git clone https://github.com/Patric-svg/hostel-vibe-app.git
cd hostel-vibe-app
npm install
```

**2. Configure Supabase.** Copy `.env.example` to `.env.local` and fill in the values from Supabase → **Project Settings → API**:

```bash
NEXT_PUBLIC_SUPABASE_URL=your-project-url
NEXT_PUBLIC_SUPABASE_ANON_KEY=your-anon-key
```

**3. Create the tables.** In Supabase → **SQL Editor**, run:

```sql
create table beds (
  id serial primary key,
  status text not null default 'available'
);

create table bookings (
  id serial primary key,
  bed_id int references beds(id),
  guest_name text not null,
  social_handle text,
  superpower text,
  created_at timestamptz default now()
);

insert into beds (status) select 'available' from generate_series(1, 12);
```

**4. Run**

```bash
npm run dev
```

Open http://localhost:3000.

| Command | Description |
|---|---|
| `npm run dev` | Start the development server |
| `npm run build` | Create a production build |
| `npm run start` | Serve the production build |
| `npm run lint` | Run ESLint |

## 📁 Project structure

```text
app/
  page.tsx            # vibe selection (home)
  map/page.tsx        # live bed map
  checkout/page.tsx   # booking form
lib/
  supabase.ts         # Supabase client
```

## 🛠️ Troubleshooting

| Problem | Cause | Fix |
|---|---|---|
| `supabaseUrl is required` on start | `.env.local` missing or not loaded | Create `.env.local` from `.env.example` and restart `npm run dev` |
| Bed map stays on "Loading live map…" | Wrong keys, or the `beds` table doesn't exist | Check the browser console; confirm the table and keys in Supabase |
| Map loads but shows no beds | Row Level Security blocks anonymous reads | Add a `select` policy for the `anon` role on `beds`, or disable RLS while developing |
| Booking fails with a permission error | RLS blocks inserts / updates | Add `insert` on `bookings` and `update` on `beds` policies for `anon` |
| Two guests booked the same bed | No database guard against double-booking | Add a unique constraint on `bookings.bed_id` (see roadmap) |
| `Port 3000 is in use` | Another dev server running | Stop it, or run `npm run dev -- -p 3001` |
| Styles missing | Tailwind not compiling | Delete `.next/` and restart `npm run dev` |

## 🗺️ Roadmap

- [ ] Guest sign-in with Supabase Auth
- [ ] Row Level Security policies for bookings
- [ ] Prevent double-booking with a database constraint
- [ ] Deploy to Vercel and add a live demo link

## 📄 License

Released under the [MIT License](LICENSE).
