# Padel Monitor

A simple web app showing Thursday evening padel court openings for Tony and the lads: 90-minute private courts starting 17:30–19:00 at Optimum Padel, Midfield Padel & Wellness Centre and Power Padel Leeds West, with Playtomic booking links and prices split four ways.

## Open it

Once GitHub Pages is enabled (below), anyone can open it at:

**https://4kvgdd9njz-svg.github.io/Muse-repo/**

No sign-in needed. It works on any phone; wide/unfolded screens show venues side by side.

## Enable GitHub Pages (one-time, repo owner)

1. Open the repo on GitHub: https://github.com/4kvgdd9njz-svg/Muse-repo
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, set Source to **Deploy from a branch**.
4. Choose branch **main**, folder **/ (root)**, and save.
5. Wait a minute or two, then open https://4kvgdd9njz-svg.github.io/Muse-repo/

## How it works

- `index.html` — the whole app (layout, filters, share button).
- `data.json` — venues, openings, criteria and the last-checked time. Future availability updates only edit this file.
- Adding a venue in the app saves it in that browser's local storage; availability for added venues is checked by Baz (Muse) and added to `data.json`.
- Booking happens on Playtomic. This app never books or holds a court.

Availability was last checked on 19 December 2026 and can change.
