# Football shirt collector app

A mobile app for people who collect football shirts. You take photos of a pile of shirts, the app works out which shirt is which, suggests club, season and player, and builds your collection from there. Other collectors can see your shirts and bid on the ones you open up for offers.

The code is private. This repo shows what the product does and how it gets built.

<p align="center">
  <img src="screenshots/overview.jpg" alt="Three app screens: picking photos, confirming a shirt the vision step recognised, and the collection view" width="100%" />
</p>

## What it does

<p align="center">
  <img src="screenshots/3-bulk-upload.jpg" alt="Picking several shirt photos at once from the camera roll" width="19%" />
  <img src="screenshots/4-vision-sortering.jpg" alt="The app reading the photos and grouping them into separate shirts" width="19%" />
  <img src="screenshots/5-vision-forslag.jpg" alt="Confirm screen with Denmark 2023/24 suggested, size L and condition 7 out of 10" width="19%" />
  <img src="screenshots/2-samling.jpg" alt="Collection view with shirts filtered by team" width="19%" />
  <img src="screenshots/6-trojeside.jpg" alt="Single shirt page with visibility set to visible" width="19%" />
</p>

1. **Upload a whole pile at once.** Pick photos straight from the camera roll. Front and back of the same shirt can be in the same batch.
2. **Vision sorts them.** The photos are grouped into separate shirts, and each shirt gets a suggested club, season and player. It keeps working in the background, so you don't have to wait on the screen.
3. **You confirm.** Check what vision found, fix it if it's wrong, add size and condition. One tap to save.
4. **Your collection.** Search, filter by team, sort by newest. Shirts with offers on them are marked.
5. **Per shirt: private, visible or open for offers.** Others can see a visible shirt but only bid on the ones you open up.

## How it's built

I build it with coding agents running in a loop I set up myself:

- Claude builds each task. A second model reviews it against written criteria, and tests have to pass before the task moves on.
- Database changes, payments and anything legal stop and wait for me. Everything else runs without me watching.
- A bot on top of the setup watches the task flow across three machines. When a task stalls or a step is missing, it fixes it within the permissions it has, or messages me for a decision.
- When something slips through, I read the logs and fix the skill or hook that let it through.

In the first two weeks of December 2026 that loop produced about 1,000 commits and 214 merged pull requests on the app.

The guardrails behind it are public: [agent-guardrails](https://github.com/eskobar95/agent-guardrails) has the fail-closed git hook, the duplicate ticket ID check and the notes on separate bot identities.

## Contact

[LinkedIn](https://www.linkedin.com/in/nicklaseskou/) · [GitHub](https://github.com/eskobar95)
