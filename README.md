# Dani — Pregnancy & Postpartum Fitness

Single-file PWA tracker built around Dani's pregnancy (due 28 Aug 2026) and postpartum
return to CrossFit and running. All data lives in `localStorage` on-device. No backend,
no login, no network calls at runtime.

## Phases & themes

| Phase | When | Theme |
|---|---|---|
| 1 — Maintain | Weeks 31–35 pregnant | Pink |
| 2 — Taper | Week 36 → birth | Pink (deeper) |
| 3A — Postpartum Rest | Day 0–14 PP | Traffic-light (red on rest days, amber on walk days) |
| 3B — Reactivation | Day 14 → GP 6-wk check | Traffic-light (amber walk-only, green strength days) |
| 3C — GP-cleared return | Week 6 → 12 PP | Sunset |
| 3D — Run + CrossFit return | Week 12 PP onwards | Baby blue |

Block C requires the **GP 6-week clearance date** to be set in Settings.
Block D requires the **load-test pass date** (Goom & Donnelly) to be set in Settings.

## Evidence base

- ACOG Committee Opinion 804 (2020) — *Physical Activity and Exercise During Pregnancy and the Postpartum Period*
- RCOG / Sport & Exercise Medicine UK guidance
- Goom, Donnelly & Brockwell (2019) — *Returning to running postnatal*
- Bø K et al. — Pelvic floor muscle training in pregnancy / postpartum

## Run locally

It's just one file — open `index.html` in a browser, or serve the folder:

```sh
python -m http.server 8766 --directory dani
# then open http://localhost:8766/
```

## Deploy to GitHub Pages

### Option A — share a repo with the main app (subdirectory)

```sh
cd "Project Fitness App"
git init
git add .
git commit -m "Add Dani pregnancy/postpartum app"
gh repo create project-fitness-app --public --source . --push
# In repo Settings → Pages: Source = main branch, Folder = / (root)
```

The app will then be live at:
`https://<your-username>.github.io/project-fitness-app/dani/`

### Option B — separate repo (cleaner URL)

```sh
cp -r dani ~/dani-fitness
cd ~/dani-fitness
git init && git add . && git commit -m "Initial commit"
gh repo create dani-fitness --public --source . --push
# Settings → Pages → main / root
```

Live at: `https://<your-username>.github.io/dani-fitness/`

## Install to iPhone home screen

1. Open the URL in Safari (not Chrome — Chrome on iOS can't install PWAs).
2. Tap **Share** → **Add to Home Screen**.
3. Launch from the home-screen icon — runs full-screen, offline-capable.

## Data backup

`localStorage` can be cleared by iOS without warning. Use **Settings → Export data (JSON)**
periodically and save the file somewhere safe. **Import data (JSON)** restores from that backup.

## When baby arrives

Open **Settings → "Baby is here — start postpartum recovery"**. This sets today as
Day 0 and switches the app into Phase 3A. Edit the actual birth date in Settings if it
arrived earlier or later than the day you tap the button.

## Disclaimer

This app is not medical advice. Always defer to midwife, GP, or pelvic health physio —
especially around the GP 6-week clearance and the load-test gate before returning to
running and CrossFit.
