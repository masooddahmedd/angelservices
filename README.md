# Angel Pro Services LLC — Website

Single-page marketing site plus a private booking dashboard for **Angel Pro Services LLC**,
an electric gate & garage door repair/installation business in Houston, TX.

## Files

| File | What it is |
|------|------------|
| `index.html` | The whole site in one self-contained file (inline CSS + JS). Public marketing page for customers, plus a login-gated owner dashboard opened from the user icon in the top-right of the header. |
| `.claude/launch.json` | Local dev-server config used during development. |

## The two views in `index.html`

- **Public page** (default) — hero, services, service area, and an appointment-booking form.
- **Owner dashboard** — click the **user icon** (top-right of the header), sign in, and the page
  swaps to a private dashboard: week schedule, requested vs. active bookings, and a
  "new appointment" scheduler. "Log out" returns to the public page.

No build step and no frameworks — open the HTML files directly, or serve the folder:

```bash
python -m http.server 8123
# then visit http://localhost:8123/index.html
```

## Before going live

- **Booking form:** the form posts to a placeholder Formspree endpoint
  (`https://formspree.io/f/REPLACE_ME`). Create a Formspree account and swap in the real endpoint.
- **Photos:** the "Recent Jobs" grid uses placeholder tiles marked `<!-- REPLACE: client photo -->`.
- **Dashboard login:** the owner dashboard uses a **client-side-only** login (username/password live
  in the page JS). This keeps out casual visitors but is **not real security**. If the dashboard
  will hold real customer data on the public web, move it behind a proper backend login.
- **Data:** dashboard bookings are stored in the browser (localStorage) for now. In production
  they should sync from the booking form's backend.

## Contact

Angel Pro Services LLC · Houston, TX · 281-206-0126
