# Reynard & Uriel's Learning Adventure — GitHub setup

## Files (upload all of them, in the main page of the repository, with these exact names)
| File | What it does |
|---|---|
| `index.html` | The game |
| `status.json` | **The on/off switches** |
| `controlpanel.html` | **Easy control panel** that writes `status.json` for you |
| `manifest.webmanifest`, `icon-192.png`, `icon-512.png` | Let phones install it like an app |
| `sw.js` | Lets it work offline after the first visit |

Your game: https://bande-j.github.io/kids-adventure/
Your control panel: https://bande-j.github.io/kids-adventure/controlpanel.html

## Share the game with someone
1. Send them the game link above (WhatsApp, SMS, email).
2. **Android (Chrome):** open the link, tap ⋮ → **Install app**. **iPhone (Safari):** Share → **Add to Home Screen**.
3. Open the control panel, add the person, and tap **📋 Copy invitation**. It gives you a ready message with the link and their personal code.

## Choose who can play (one person at a time)
Everyone gets their own **code**. You can switch any person off without affecting the others.
1. Open the control panel. Tap **➕ Add a person**, type a name, tap 🎲 to make a code.
2. Add a person for **every phone that should keep playing — including yourself, Reynard and Uriel.**
3. Tick **Only people with a code can play**.
4. Tap **📋 Copy**, then **✏️ Open status.json on GitHub**. Select everything, **paste**, then **Commit changes**.
5. Wait 1–2 minutes. Each phone asks for its code the next time it opens the game while online. The phone remembers the code.

To block one person later: open the control panel, tap **⬇️ Load what is on GitHub now**, untick that person, copy, paste into GitHub, commit. Only that person is blocked, and they see your message. Tick them again to let them back in.
- The master switch **Game is ON for everyone** still blocks everybody at once.
- A person can see "🔑 Access code" in the game's menu to change their code.
- Codes are stored scrambled on GitHub (nobody can read them from `status.json`). Keep the codes list safe: the control panel remembers it on the device where you use it.
- This is a friendly lock for family and friends, not bank-level security.

## Limits to know about
- A phone that is **offline** keeps its last known state until it connects. A blocked phone stays blocked offline.
- To also lock phones that stay offline for a long time, open `index.html`, find `OFFLINE_LIMIT_DAYS` and set it to e.g. `14`.
- This is a lock on the game, not on the phone. It cannot remove the app.

## Updating the game later
1. Replace `index.html` on GitHub (Add file → Upload files, same name, then Commit).
2. In `sw.js` change `kids-adventure-v8` to `kids-adventure-v9`.
3. In `index.html` change `APP_VERSION = 8` to `9`, and in the control panel set the latest version to 9 (or in `status.json` `"latestVersion": 9`).
Phones then show **"A new version is ready - tap to update"**. Points and stars are kept.

## If you make an APK (WebIntoApp or similar)
- Build the APK from the **latest** `index.html`. The game checks the full address in `STATUS_URL`
  (near the bottom of `index.html`), so the switches work inside the APK too.
  If you ever change your GitHub name or repository name, change that address (and the links in `controlpanel.html`).
- An APK made this way runs in the phone's built-in web view, which usually **cannot talk** (and cannot listen).
  Open the game's menu → **🔊 Sound checks** to see what that app can do.
- The version installed from Chrome (**Install app**) can talk, listen, work offline and obey the switches.
- The APK and the Chrome-installed app are separate: each keeps its own points and stars.
