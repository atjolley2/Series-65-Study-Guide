# Series 65 practice

A phone-friendly practice app for the Series 65 exam: topic practice, five full practice exams,
plain-language explanations, and separate progress for each person (name + 4-digit code).

## Files

| File | What it is |
| --- | --- |
| `public/index.html` | The app |
| `public/questions.js` | The question bank (650 exam questions + 240 topic questions) |
| `public/firebase-config.js` | Your Firebase settings (fill this in) |
| `firebase.json` | Tells Firebase to host the `public` folder |
| `firestore.rules` | Database access rules |

## One-time setup

1. In the [Firebase console](https://console.firebase.google.com), create a project (or open yours).
2. **Build > Firestore Database > Create database** (production mode, any location).
3. **Project settings > Your apps > Add app > Web**. Copy the `firebaseConfig` values into
   `public/firebase-config.js`, replacing `null`.
4. Install the Firebase tool on your computer (needs [Node.js](https://nodejs.org)):
   `npm install -g firebase-tools`
5. `firebase login`

## Deploy

From this folder:

```
firebase deploy --project YOUR_PROJECT_ID
```

It prints the site address (`https://YOUR_PROJECT_ID.web.app`). Open it on your phone and use
"Add to Home Screen".

## Adding questions

Each question in `public/questions.js` is one line. The **first** choice is always the correct one
(the app shuffles them on screen). Lines with `t:1` are topic practice; lines without it are dealt
into the practice exams, so adding or removing those reshuffles which exam each question lands in.

## Good to know

- The 4-digit code prevents accidental mix-ups. It is not real security, and the database rules let
  anyone with the site address read or change progress.
- Without a Firebase config, the app still works and saves progress on each device only.
