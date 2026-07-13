# Angel Pro Services LLC — Website

Single-page marketing site plus a private booking dashboard for **Angel Pro Services LLC**,
an electric gate & garage door repair/installation business in Houston, TX.

## Files

| File | What it is |
|------|------------|
| `index.html` | Public marketing site. Mobile-first, self-contained (inline CSS + JS). Hero, services, service area, and an appointment-booking form. |
| `schedule.html` | Private owner dashboard (login-gated). Week schedule, requested vs. active bookings, and a "new appointment" scheduler. |
| `.claude/launch.json` | Local dev-server config used during development. |

No build step and no frameworks — open the HTML files directly, or serve the folder:

```bash
python -m http.server 8123
# then visit http://localhost:8123/index.html
```

## Before going live

- **Booking form:** the form posts to a placeholder Formspree endpoint
  (`https://formspree.io/f/REPLACE_ME`). Create a Formspree account and swap in the real endpoint.
- **Photos:** the "Recent Jobs" grid uses placeholder tiles marked `<!-- REPLACE: client photo -->`.
- **Dashboard login:** `schedule.html` uses a **client-side-only** login (username/password live
  in the page JS). This keeps out casual visitors but is **not real security**. If the dashboard
  will hold real customer data on the public web, move it behind a proper backend login.
- **Data:** dashboard bookings are stored in the browser (localStorage) for now. In production
  they should sync from the booking form's backend.

## Contact

Angel Pro Services LLC · Houston, TX · 281-206-0126
