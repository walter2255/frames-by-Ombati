# Frames by Ombati — website

## What's in this folder
| File | What it is |
|---|---|
| `index.html` | The whole public website (design, prices, booking form, calendar) |
| `admin.html` | Your private bookings page (`yoursite.com/admin.html`) |
| `netlify/functions/availability.mjs` | Tells the calendar which days are full |
| `netlify/functions/book.mjs` | Saves a booking and enforces **3 per day** |
| `netlify/functions/admin.mjs` | Powers your admin page (password-protected) |
| `lib/bookings.mjs` | Shared settings: daily limit, full-day packages, notice period |
| `package.json`, `netlify.toml` | Netlify settings |

## How booking works
- The calendar on the site shows open days. A day with **3 bookings turns gray** and can't be picked.
- **Full-day packages** (all weddings, Quince Celebration, Fashion Campaign, Modeling Pro Book,
  Product Brand Day, Corporate Brand Story) take the whole day, so they need a completely open day.
- Customers can book from 2 days ahead up to 1 year ahead.
- Every request is saved (Netlify Blobs) **and** emailed to you (Netlify Forms).
- Two people can't grab the last spot at the same time; the second one is told to pick another day.

## Deploy (use GitHub; drag-and-drop does NOT run the booking functions)
1. Create a GitHub repo and push this folder:
   ```bash
   git init && git add . && git commit -m "Frames by Ombati site"
   git branch -M main && git remote add origin <your-repo-url> && git push -u origin main
   ```
2. Netlify -> **Add new project -> Import an existing project -> GitHub** -> pick the repo.
   Build command: leave empty. Publish directory: `.` -> **Deploy**.
   Netlify installs `@netlify/blobs` and builds the functions automatically.
3. **Admin password:** Site configuration -> **Environment variables** -> Add variable
   `ADMIN_KEY` = a long password only you know. Then **Deploys -> Trigger deploy**.
4. **Email alerts:** Forms -> **Enable form detection**, redeploy once, then
   Forms -> **Form notifications** -> Add notification -> Email -> `framesbyombati@gmail.com`.
5. **Test:** book a test session on your live site, open `yoursite.com/admin.html`,
   enter your `ADMIN_KEY`, and cancel the test booking.

Every `git push` after that redeploys the site automatically.

## Your admin page (`/admin.html`)
- See every upcoming booking by day, with tap-to-call, text and email links.
- **Mark confirmed** once the retainer is paid.
- **Cancel** if they don't pay or you decline; this frees the spot on the calendar.
- **Block a day** (days off, Walmart shifts, class) so it shows gray to customers.

## Changing things later
- Daily limit, notice period, full-day packages: top of `lib/bookings.mjs`
  (if you change the full-day list, change `FULL_DAY` in `index.html` to match).
- Prices and packages: the `CATS` array near the bottom of `index.html`.
- Holiday mini seasons: the `seasons` list inside the `minis` entry of `CATS`.
- Add-ons: the `ADDONS` array. Contact details: search for `framesbyombati@gmail.com` and `628-5016`.

## Cost
All of this runs on Netlify's free plan. Page views, bookings and form emails use your
300 monthly credits; a small local business stays well under that.
