# AWEC Fests

Static festival platform for **Ashoka Women's Engineering College (Autonomous), Kurnool**. Visual language takes cues from [ashokacollege.in](https://www.ashokacollege.in/) (wine, gold, campus photography, CULT / Aavishkar energy). Data is mock JSON so you can swap in a backend later without rewriting the UI.

## Run

```bash
npm install
npm run dev
```

Production build: `npm run build` then `npm run preview`.

## Mock data (`public/data`)

| File | Use |
| --- | --- |
| `college.json` | Institution copy, contact, stats |
| `festivals.json` | Aavishkar, Spandan, APL, Aarambh, CULT Carnival… |
| `events.json` | Competitions nested under a `festivalId` |
| `schedule.json` | Timetable days |
| `gallery.json` | Photo captions |
| `announcements.json` | Home marquee |
| `registrations.json` | Seed teams |

Registration form **appends to `localStorage` (`awec-fest-regs`)**. Replace that submit handler in `src/main.js` with `fetch('/api/registrations', { method: 'POST', ... })` when the API exists. Keep the same JSON field names.

## Hash routes

`#/` · `#/festivals` · `#/festivals/:id` · `#/events` · `#/events/:id` · `#/schedule` · `#/gallery` · `#/register` · `#/about`
