# Bini's Fortnite Shop - Discord Bot

A Discord bot for your server that tracks V-Bucks balances, takes gift requests, and lets admins approve, reject, and deliver them with buttons.

## What it does

- **Balances**: every member has a V-Bucks balance stored in a database. Balances can never go below 0.
- **Gift requests**: members use `/redeem` to ask for a gift. An embed appears in your `#gift-requests` channel with Approve, Reject, and Mark as delivered buttons.
- **Charging**: money is only taken when an admin presses **Mark as delivered**. Approving or rejecting never charges anyone, and a request can only be charged once.
- **Admin panel**: admin-only commands for balances, pending requests, member history, and statistics.
- **History**: every balance change and every request action is saved in the database.

## Commands

| Command | Who | What it does |
|---|---|---|
| `/balance` | Everyone | Shows your balance |
| `/balance user:@member` | Admins | Shows another member's balance |
| `/history` | Everyone | Shows your last 15 transactions |
| `/redeem item:` | Everyone | Submits a gift request |
| `/cancelrequest request_id:` | Everyone | Cancels your own pending or approved request (no charge) |
| `/balanceadmin add user: amount:` | Admins | Adds V-Bucks |
| `/balanceadmin remove user: amount:` | Admins | Removes V-Bucks (cannot go below 0) |
| `/balanceadmin set user: amount:` | Admins | Sets an exact balance |
| `/admin pending` | Admins | Lists pending gift requests |
| `/admin history user:` | Admins | Shows a member's transaction history |
| `/admin stats` | Admins | Shows shop statistics |

Admin buttons on a gift request:
- **Approve**: asks for the agreed price, then marks the request approved (no charge yet).
- **Reject**: marks the request rejected (no charge).
- **Mark as delivered**: charges the agreed price and marks the request delivered.

---

## Part 1: Create the Discord bot

1. Go to https://discord.com/developers/applications and click **New Application**. Name it "Bini's Fortnite Shop".
2. In the left menu, click **Bot**.
3. Click **Reset Token**, then **Copy**. Save this token somewhere safe. Anyone with it can control your bot, so never share it or put it in code.
4. On the same page, leave the privileged intents **off**. This bot does not need them.
5. In the left menu, click **OAuth2 -> URL Generator**.
   - Under **Scopes**, tick `bot` and `applications.commands`.
   - Under **Bot Permissions**, tick `Send Messages` and `Embed Links`.
   - Copy the generated URL at the bottom, open it in your browser, choose your server, and click **Authorize**.

## Part 2: Create the gift channel

1. In Discord, create a channel called `#gift-requests`. Only admins should be able to read it, or at least only admins should be able to press buttons (the bot checks admin rights on every click either way).
2. Make sure the bot's role can **View Channel** and **Send Messages** there.
3. Turn on Developer Mode: Discord **User Settings -> Advanced -> Developer Mode**.
4. Right-click `#gift-requests` -> **Copy Channel ID**. Save it.
5. Right-click your server name -> **Copy Server ID**. Save it.

## Part 3: Run the bot on your computer first (recommended)

You need **Python 3.11 or newer**. Check with `python --version` (or `python3 --version` on Mac).

1. Create a folder called `fortnite-shop` and put these five files in it: `bot.py`, `requirements.txt`, `.env.example`, `.gitignore`, `README.md`.
2. Open a terminal in that folder.
   - Windows: open the folder in File Explorer, click the address bar, type `cmd`, press Enter.
   - Mac: right-click the folder -> **New Terminal at Folder**, or use Terminal and `cd` into it.
3. Create a virtual environment:
   - Windows: `python -m venv venv` then `venv\Scripts\activate`
   - Mac/Linux: `python3 -m venv venv` then `source venv/bin/activate`
4. Install the libraries:
   ```
   pip install -r requirements.txt
   ```
5. Create your secrets file. Copy `.env.example` and rename the copy to `.env`. Open `.env` and fill in:
   - `DISCORD_TOKEN` = your bot token
   - `GIFT_REQUESTS_CHANNEL_ID` = the channel ID
   - `GUILD_ID` = your server ID
   - `DATABASE_PATH` = `data/bot_data.db`
6. Start the bot:
   ```
   python bot.py
   ```
   You should see `Logged in as ...` and `Synced N slash commands`. Keep this window open. Press `Ctrl + C` to stop the bot.
7. In Discord, type `/balance`. If it appears and answers, the bot works.

**Make yourself an admin for testing:** give your own Discord role the **Administrator** permission in Server Settings -> Roles.

**Test the whole flow once in your server:**
1. `/balanceadmin add user:@you amount:1000`
2. `/redeem item: Renegade Raider skin` (the request appears in `#gift-requests`)
3. Press **Approve**, enter `500`
4. Press **Mark as delivered**. Check `/balance`. It should now show 500.
5. `/history` shows every change.

## Part 4: Put the bot online with GitHub and a hosting provider

### 4a. Put the code on GitHub
1. Create a free account at https://github.com and click **New repository**. Name it `fortnite-shop`. Set it to **Private**.
2. Upload the files. Easiest way: on the repository page, click **uploading an existing file**, drag in `bot.py`, `requirements.txt`, `.env.example`, `.gitignore`, `README.md`, and click **Commit changes**.
3. **Do NOT upload `.env` or any `.db` file.** The `.gitignore` file blocks them, but double-check the file list on GitHub.

### 4b. Choose a host, and be honest about free plans
- The bot must run **all the time** to answer commands, so it needs a process that keeps running.
- The database must be stored on **persistent storage**. A normal app disk is erased every time the app restarts or redeploys, which deletes all balances and history.
- **No provider with a guaranteed free plan offers both 24/7 uptime and persistent storage.** Free tiers and trial credits come and go and can sleep or stop your app. Check current pricing before you commit.
- **Recommended:** a small paid plan on a provider with volumes, such as **Railway** (Hobby plan, which includes volumes), or **Fly.io** (volumes, card required). Also fine: a small VPS (for example Hetzner or DigitalOcean) if you are comfortable with a Linux server.
- Render's free plan does not support persistent disks. Do not use it for this bot, because you would lose the database.

### 4c. Deploy on Railway (example steps)
1. Sign up at https://railway.app with your GitHub account and upgrade to a plan that includes volumes.
2. Click **New Project -> Deploy from GitHub repo** and choose `fortnite-shop`. Allow Railway access to the repository when asked.
3. **Install command:** Railway detects `requirements.txt` and installs packages automatically. If you need to set it manually, go to the service's **Settings -> Build** and use:
   ```
   pip install -r requirements.txt
   ```
4. **Start command:** go to **Settings -> Deploy -> Start Command** and enter:
   ```
   python bot.py
   ```
5. **Environment variables:** go to the **Variables** tab and add:
   | Name | Value |
   |---|---|
   | `DISCORD_TOKEN` | your bot token |
   | `GIFT_REQUESTS_CHANNEL_ID` | your channel ID |
   | `GUILD_ID` | your server ID |
   | `DATABASE_PATH` | `/app/data/bot_data.db` |
6. **Persistent storage (very important):** go to the service's **Volumes** section, click **Add Volume**, and set the mount path to `/app/data`. Without this step, your database is lost on every restart or redeploy.
7. Deploy. Railway builds and starts the bot. The bot is now online, and `/balance` should work in Discord.

Other providers work the same way in principle: install command, start command, environment variables, a persistent volume mounted at a folder, and `DATABASE_PATH` pointing inside that folder.

### 4d. Check the logs
- Railway: open your service, go to **Deployments**, click the latest deployment, then **View Logs**.
- Look for `Logged in as ...` (good) and any red `ERROR` lines.

### 4e. Restart the bot
- Railway: open your service, go to **Deployments**, and click **Restart** (or redeploy the latest commit).
- After a code change: push to GitHub and Railway redeploys automatically.

### 4f. Back up your database
Your balances live in one file. Download a copy now and then (for example, use Railway's volume browser, or ask the host how to download files from a volume). Store copies somewhere safe. If you lose the file, you lose all balances and history.

---

## Security notes
- The bot **never asks for Epic Games passwords or 2FA codes**. Do not give them to anyone, even someone claiming to be an admin.
- The token lives only in environment variables, never in code.
- Admin rights are checked on the server for every command and every button click. Hiding a button is not treated as security.
- Balances cannot go negative. Changes happen inside database transactions, so a failed step rolls everything back.
- A gift request can only be charged once. The bot tracks a `charged` flag, and the database also refuses a second charge for the same request.
- Run only **one copy** of the bot. SQLite works best with a single running instance. Do not scale to multiple copies.

## Troubleshooting
- **Slash commands do not appear:** make sure `GUILD_ID` is set correctly and that the bot was invited with the `applications.commands` scope. Restart the bot.
- **"The gift request channel is not set up yet":** check `GIFT_REQUESTS_CHANNEL_ID`, and make sure the bot can see and post in that channel.
- **Buttons say "This interaction failed":** check the logs. Make sure the bot is still running.
- **Balances reset after a restart:** `DATABASE_PATH` points somewhere that is not persistent. Fix the volume setup in Part 4c.
- **`DISCORD_TOKEN is missing`:** the environment variable is not set, or the `.env` file is not in the same folder as `bot.py`.
