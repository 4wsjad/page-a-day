# 📚 Page-a-Day

A fun, multi-user **book reading pace calculator and tracker**. Tell it how
many pages a book has and how many days you want to finish it in, and it
works out your daily reading target — then lets you track progress on a
personal shelf and celebrate finished books on a milestone board.

🔗 **Live:** https://page-a-day-asjad-29f67.web.app

![Login screenshot](screenshots/login.png)
![Calculator screenshot](screenshots/calculator.png)

## Features
- **Pages-per-day calculator** — animated, interactive, with reading-time estimates and a finish-date prediction.
- **Accounts** — email/password or Google sign-in via Firebase Auth, each user's data kept private with Firestore security rules.
- **Guest mode** — try the app instantly with no account; data is kept in the browser via `localStorage`.
- **My Shelf** — add books, track pages read, mark finished.
- **Milestones** — stats, unlockable badges, and a "finished wall" of completed books.

## Tech stack
- Vanilla HTML / CSS / JavaScript (no build step, no framework)
- [Firebase](https://firebase.google.com) — Authentication, Firestore, Hosting

## Files
| File | What it is |
|---|---|
| `login.html` | Login / sign-up / Google / Guest entry page |
| `shelf.html` | My Shelf + Milestone board |
| `book-calculator.html` | The pages-per-day calculator |
| `js/firebase-config.js` | Firebase project keys |
| `css/app.css` | Shared styles |
| `index.html` | Redirects to `login.html` (for GitHub Pages) |

## Setup
See [`SETUP.md`](SETUP.md) for how to connect your own Firebase project.

## Deploy
```
firebase deploy
```
