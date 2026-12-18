# Reynard & Uriel's Learning Adventure — GitHub setup

## Files (upload all of them)
| File | What it does |
|---|---|
| `index.html` | The game |
| `status.json` | **The on/off switch** |
| `manifest.webmanifest`, `icon-192.png`, `icon-512.png` | Let phones install it like an app |
| `sw.js` | Lets it work offline after the first visit |

## Put it online (free, about 5 minutes)
1. On github.com create a **public** repository, for example `kids-adventure`.
2. Click **Add file → Upload files**, drag in all the files above, and **Commit**.
3. Go to **Settings → Pages**. Under *Build and deployment* choose **Deploy from a branch**, branch **main**, folder **/ (root)**, then **Save**.
4. After a minute your game is at `https://YOUR-NAME.github.io/kids-adventure/`.

## Install on a phone
- **Android (Chrome):** open the link, tap ⋮ → **Install app** (or *Add to Home screen*).
- **iPhone (Safari):** open the link, tap Share → **Add to Home Screen**.
The microphone also works properly from this https link. Allow it when asked.

## Switch the game on or off
Open `status.json` on GitHub, click the pencil ✏️, change it, then **Commit changes**.

```json
{
  "enabled": false,
  "message": "The game is resting. See you tomorrow!",
  "notice": "",
  "latestVersion": 6
}
```
- `"enabled": false` locks the game. `true` unlocks it.
- `message` is what the child sees on the lock screen.
- `notice` is a short note on the welcome screen (leave `""` for none).
- GitHub takes 1–2 minutes to publish a change. A phone obeys it the next time the game is opened or comes back to the screen while the phone is online.
- A phone that was locked stays locked even if it goes offline.

### Limits to know about
- A phone that is **offline** keeps its last known state until it connects.
- To also lock phones that stay offline for a long time, open `index.html`, find `OFFLINE_LIMIT_DAYS` and set it to e.g. `14`.
- This is a lock on the game, not on the phone. It cannot remove the app.

## Updating the game later
1. Replace `index.html` on GitHub.
2. In `sw.js` change `kids-adventure-v6` to `kids-adventure-v7`.
3. In `index.html` change `APP_VERSION = 6` to `7`, and in `status.json` set `"latestVersion": 7`.
Phones then show **"A new version is ready - tap to update"**. Points and stars are kept.
