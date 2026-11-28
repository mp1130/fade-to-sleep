# Fade to Sleep

Sleep training tracker for two phones. The app is a web page on GitHub Pages. The log lives in a separate **private** repo, so it never goes public. Each phone keeps a copy and syncs every minute, when you open the app, and right after you log something.

## Part 1: GitHub (one time)

### App repo (public)
1. Sign in at github.com.
2. Top right, click **+**, then **New repository**.
3. Name it `fade-to-sleep`. Pick **Public**. Click **Create repository**.
4. On the empty repo page, click **uploading an existing file**.
5. Drag in every file from this folder: `index.html`, `manifest.webmanifest`, `icon-180.png`, `icon-192.png`, `icon-512.png`, `README.md`. Click **Commit changes**.
6. Click **Settings** (top of the repo). In the left sidebar under **Code and automation**, click **Pages**.
7. Under **Build and deployment**, set **Source** to **Deploy from a branch**. Set the branch to **main** and the folder to **/ (root)**. Click **Save**.
8. Wait a minute or two and refresh. Your link shows at the top of the Pages screen: `https://YOUR-USERNAME.github.io/fade-to-sleep/`

### Data repo (private)
1. Click **+**, then **New repository**.
2. Name it `fade-to-sleep-data`. Pick **Private**. Turn on **Add a README**. Click **Create repository**.

### Token
1. Open this link (it fills in the name and the Contents permission):
   https://github.com/settings/personal-access-tokens/new?name=Fade%20to%20Sleep%20sync&description=Lets%20the%20Fade%20to%20Sleep%20app%20read%20and%20save%20the%20sleep%20log&expires_in=366&contents=write
2. Under **Repository access**, pick **Only select repositories**, then choose `fade-to-sleep-data`.
3. Under **Permissions**, check that **Contents** says **Read and write**.
4. Click **Generate token**. Copy it right away (it starts with `github_pat_`). GitHub only shows it once.
5. Send it to both phones in a private message or AirDrop. Delete the message after you paste it.

## Part 2: Each phone

### iPhone
1. Open your app link in Safari.
2. Tap the **•••** button by the address bar, then **Share**. (With the Top or Bottom tab layout, tap **Share** directly.)
3. Scroll down and tap **Add to Home Screen**. Leave **Open as Web App** on. Tap **Add**.
4. Open **Fade to Sleep** from the Home Screen icon, not from Safari. The icon keeps its own storage, so connect from there.
5. Tap the gray pill at the top right that says **This phone only**.
6. Paste the token. Your username and `fade-to-sleep-data` are already filled in. Tap **Connect**. The pill turns green and says **Synced**.

### Android
1. Open your app link in Chrome.
2. Tap **⋮** (top right), then **Add to Home screen** (or **Install app**), then **Install**.
3. Open it from the home screen, tap the pill at the top right, paste the token, tap **Connect**.

### Then
Set up the plan on **one** phone (Tonight tab, **Set up the plan**). The other phone picks it up within a minute, or right away when you open it.

## Good to know
- The **Day** tab plans naps and feeds around each night's bedtime and adjusts as you log them. Add daycare's nap times after pickup.
- Both of you can log the same night. Changes merge field by field, and the newest change wins.
- No signal at 2 am? The phone keeps the log and syncs when it's back.
- The token only works on `fade-to-sleep-data`, and only to read and save files. It's stored on each phone, never in either repo.
- The token lasts a year. To replace it, make a new one with the same link and paste it in the sync screen on both phones.
- Lost a phone? Delete the token in GitHub **Settings**, **Developer settings**, **Personal access tokens**, **Fine-grained tokens**, then make a new one.
- Settings, Backup in the app copies the whole log as text, if you ever want an extra copy.
