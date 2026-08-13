# AjoSave 🇳🇬

> A digital **Ajo / Esusu** rotating-savings platform, built in public over 100 days.

**Ajo** (also called **Esusu** or a "contribution") is a traditional West African group-savings system: a circle of people each contribute a fixed amount on a set schedule, and every cycle one member collects the whole pot. It rotates until everyone has had their turn. AjoSave brings that trusted, offline tradition into a modern Android app — with clear tracking of who has paid, whose turn it is to collect, and when the next contribution is due.

This repository is a **#100DaysOfCode** build-in-public project: one real app, shipped a little every day, documented on LinkedIn. Follow along → [Tolu Daniels on LinkedIn](https://www.linkedin.com/in/tolu-daniels/).

---

## ✨ What it does

- **Authentication** — sign up, log in, profile, password management.
- **Savings groups** — create or join a group, set the contribution amount and frequency (weekly / monthly), set start & end dates, and view members.
- **Contribution tracking** — record contributions, see who has paid, spot outstanding and late payments, and browse full contribution history.
- **Dashboard** — total contributed, current savings cycle, next contribution date, group progress, and personal history at a glance.
- **Notifications** — contribution reminders, payment confirmations, and upcoming-due-date nudges.
- **Group admin** — approve and manage members, track payments, and manage contribution cycles.

---

## 🛠️ Tech stack

| Area | Choice |
|------|--------|
| Language | Kotlin |
| UI | Jetpack Compose (Material 3) |
| Architecture | MVVM + a light Clean Architecture split (`data` / `domain` / `ui`) |
| Dependency injection | Hilt |
| Async | Coroutines + Flow |
| Local storage | Room (**source of truth — offline-first**) |
| Backend & sync | Firebase (Auth, Firestore, Cloud Messaging) |
| Background work | WorkManager (scheduled reminders) |
| Navigation | Navigation-Compose (type-safe routes) |
| Testing | JUnit, Turbine, Compose UI tests, screenshot tests |
| CI | GitHub Actions |

**Design principle: offline-first.** The app works fully offline with Room as the source of truth; the cloud is layered on as a sync mechanism, not a dependency. You can always create a group and record payments without a connection.

---

## 🧱 The domain model

The whole app is built around six ideas:

- **User** — a person (name, email, phone, avatar).
- **Group** — a savings circle (name, contribution amount, frequency, start/end dates, admin, payout order).
- **Membership** — links a user to a group (status: pending / approved, join date, payout position).
- **Cycle** — one round of the group (cycle number, due date, the member who receives the pot, status).
- **Contribution** — one member's payment in one cycle (amount, paid date, status: paid / outstanding / late).
- **Payout** — the pot handed to the recipient of a cycle.

The interesting engineering lives in three places: fairly **rotating the payout** each cycle, **tracking who has paid** in the current cycle, and **advancing cycles** on schedule.

> 💡 Money is stored in **minor units (kobo)** as `Long`, never as `Double` — floating-point rounding has no place near people's savings.

---

## 🗺️ Roadmap

Built over 100 days in ten phases:

| Days | Phase |
|------|-------|
| 1–10 | Kotlin fundamentals → the `domain` model & business logic |
| 11–20 | Jetpack Compose fundamentals → a reusable UI component kit |
| 21–30 | Designing the app UI (theme + all screens) |
| 31–40 | Navigation + app architecture (multi-module, Hilt) |
| 41–50 | ViewModel + state management (UDF, StateFlow) |
| 51–60 | Room database (fully working offline) |
| 61–70 | Savings groups + contributions (the core engine) |
| 71–80 | Authentication + backend / API (Firebase) |
| 81–90 | Notifications + advanced & admin features |
| 91–100 | Testing, polishing & final showcase |

The full day-by-day plan lives in [`ROADMAP.md`](ROADMAP.md).

---

## 📈 Progress

**Day 0 / 100** — project kicked off on 2026-08-11.

<!-- Update this as you go — it becomes your portfolio timeline -->

| Milestone | Day | Status |
|-----------|-----|--------|
| Domain modelled | 10 | ⬜ |
| Full UI designed | 30 | ⬜ |
| App has state management | 50 | ⬜ |
| Works fully offline | 60 | ⬜ |
| A full savings cycle runs | 70 | ⬜ |
| Multi-device sync | 80 | ⬜ |
| Shipped 🎉 | 100 | ⬜ |

---

## 📸 Screenshots

_Coming soon — screenshots and a demo video will land here as the UI comes together._

<!--
| Dashboard | Group detail | Create group |
|-----------|--------------|--------------|
| ![](docs/screenshots/dashboard.png) | ![](docs/screenshots/group.png) | ![](docs/screenshots/create.png) |
-->

---

## 🚀 Getting started

```bash
# 1. Clone
git clone https://github.com/<your-username>/ajosave.git

# 2. Open in Android Studio (latest stable)

# 3. (From Phase 8 onward) add your own google-services.json for Firebase

# 4. Run on an emulator or device (min SDK 24)
```

_No Firebase setup is required to run the app in its early, offline-first phases._

---

## 📚 Following along

I'm documenting every day of this build on LinkedIn — the wins, the bugs, and the lessons.

- **LinkedIn:** [Tolu Daniels](https://www.linkedin.com/in/tolu-daniels/) 
- **Hashtags:** `#100DaysOfCode` · `#AndroidDev` · `#JetpackCompose` · `#Kotlin`

---

## 👤 Author

**Tolu (Oyebamiji Tolulope Daniel)** — Android Engineer, building in Kotlin & Jetpack Compose.
Ibadan, Nigeria · [Tolu Daniels on LinkedIn](https://www.linkedin.com/in/tolu-daniels/) 

---

## 📄 License

Released under the MIT License — see [`LICENSE`](LICENSE) for details.
