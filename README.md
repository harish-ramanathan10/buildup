# BuildUp

A city-building game for 2–4 players in the browser. Play solo against the computer, pass one screen around, or play online with friends.

## Put it online (about 15 minutes)

### 1. Finish the Firebase database
`firebase-config.js` already holds the BuildUp project's config.
1. In the Firebase console for **buildup-427fd**, open **Build → Realtime Database** and click **Create Database**. Choose **United States (us-central1)** so the database address matches the config, choose **Start in locked mode**, and click **Enable**. If you pick another location, copy the database URL shown at the top of that page into `databaseURL` in `firebase-config.js`.
2. Open the **Rules** tab, delete everything, paste the contents of `database.rules.json`, and click **Publish**.

### 2. Publish on GitHub Pages
1. Go to https://github.com/new, name the repository (for example `buildup`), make it **Public**, and click **Create repository**.
2. Click **uploading an existing file**, drag in all the files from this folder (`index.html`, `firebase-config.js`, `database.rules.json`, `README.md`, `.nojekyll`), and click **Commit changes**.
3. Open **Settings → Pages**. Under **Build and deployment**, set **Source** to **Deploy from a branch**, then **Branch** to `main` and `/ (root)`, and click **Save**.
4. After a minute or two, the page shows your link: `https://YOUR-NAME.github.io/buildup/`

### 3. Play with friends
1. Open your link, set one or more seats to **Online friend**, and click **Start building**.
2. Send friends the invite link the game shows. Keep your tab open: your browser runs the game.
3. Friends open the link, type a name, and join. When everyone is in, start the match.

If a friend's connection drops, a computer player takes their seat so the game can continue.

## Notes
- The Firebase config is meant to be public. The rules only allow the small messages the game sends, under `peers/`.
- The free Spark plan is more than enough. A match sends well under 1 MB.
- If `firebase-config.js` still contains `YOUR_...`, online play falls back to the free PeerJS service, which also works but can be blocked on some networks.
- Updating the game later: upload the new `index.html` to the repository. Keep your `firebase-config.js`.
