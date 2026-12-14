# Hostel Vibe

A hostel booking app where travellers choose a dorm by its vibe, pick an exact bunk on a live bed map and reserve it. Built with Next.js and Supabase.

## Features

- **Vibe-based dorms**: browse rooms by style, such as Digital Nomads or Early Risers
- **Live bed map**: bed availability is loaded from Supabase, and booked bunks are marked as unavailable
- **Checkout**: guests enter their name and an optional social handle; the booking is saved and the bed is marked as booked
- **Responsive UI** styled with Tailwind CSS

## Tech stack

Next.js (App Router) · React · TypeScript · Tailwind CSS · Supabase

## Getting started

### 1. Install

```bash
git clone https://github.com/Patric-svg/hostel-vibe-app.git
cd hostel-vibe-app
npm install
```

### 2. Configure Supabase

Copy `.env.example` to `.env.local` and fill in your Supabase project's values:

```bash
NEXT_PUBLIC_SUPABASE_URL=your-project-url
NEXT_PUBLIC_SUPABASE_ANON_KEY=your-anon-key
```

The app uses two tables:

| Table | Columns used |
|---|---|
| `beds` | `id`, `status` |
| `bookings` | `bed_id`, `guest_name`, `social_handle`, `superpower` |

### 3. Run

```bash
npm run dev
```

Then open http://localhost:3000.

## Scripts

| Command | Description |
|---|---|
| `npm run dev` | Start the development server |
| `npm run build` | Create a production build |
| `npm run start` | Serve the production build |
| `npm run lint` | Run ESLint |

## Project structure

```
app/
  page.tsx            # vibe selection (home)
  map/page.tsx        # live bed map
  checkout/page.tsx   # booking form
lib/
  supabase.ts         # Supabase client
```

## Roadmap

- [ ] Guest sign-in with Supabase Auth
- [ ] Row Level Security policies for bookings
- [ ] Prevent double-booking with a database constraint
- [ ] Deploy to Vercel and add a live demo link

## License

Released under the [MIT License](LICENSE).
