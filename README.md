<p align="center"><img src="app/static/icon-512.png" alt="" width="96"></p>

<h1 align="center">Untrace</h1>

<p align="center"><em>Scrub your digital footprint, one old account at a time.</em></p>

> [!WARNING]
> **This app was written by AI (Claude) for my own personal use.**
> It has not been professionally reviewed or audited. You're free to use, copy and modify it,
> but **entirely at your own risk**. It comes with no warranty and no support, and I accept no
> responsibility for any data loss, security issues or other problems that result from using it.
> Released under the [MIT License](LICENSE).

A small self-hosted web app for working through your old online accounts and
deleting the ones you no longer need — a little at a time.

![Cleanup: one suggested account at a time, with the status bar above](docs/screenshots/cleanup.png)

1. **Import** a Bitwarden export (`.json` or `.csv`; other password managers' CSVs work too).
   Only names, URLs, usernames, folders and dates are kept — passwords, 2FA seeds and notes are discarded.
   **Recommended:** export as `.csv` and delete the password columns yourself before uploading
   (see [Preparing your export](#preparing-your-export)).
   **Or sync straight from Bitwarden** with an API key, and delete logins from your vault from inside the
   app (see [Bitwarden sync](#bitwarden-sync-optional)).
2. **Triage** (optional): rapid-fire Keep / Delete / Not sure, with keyboard shortcuts `K` `D` `S`.
3. **Cleanup**: the app suggests one account at a time. Do as many or as few as you like: click
   **Next account** for another. Accounts you queued for deletion
   come first, then unreviewed ones — oldest-touched first, since those are most likely forgotten.
   Each card links to the site, shows every status as a button, and includes a GDPR erasure
   email template (subject and body, each with a copy button) for accounts you're deleting.
4. **How to delete** (optional): on the Settings page, paste an API key for Claude, ChatGPT or Gemini to look up,
   with web search, how to delete every account marked *To delete*. Each card then shows the answer with a link to
   the deletion page or an **Email** button that opens the erasure request, addressed and filled in. Only each
   account's website and name are sent. The key is used for that run only and never saved.
5. **Track** each account as *To review → To delete → Deletion requested → Deleted* (or *Keeping* / *Site gone*).
   Requests older than 14 days resurface as follow-ups, and deleted accounts remind you to remove them
   from your password manager.

| Triage | Accounts |
| --- | --- |
| ![Triage: Keep, Delete or Not sure](docs/screenshots/triage.png) | ![Accounts: search, filter and bulk-update](docs/screenshots/accounts.png) |

## Run it

```bash
docker run -d --name untrace -p 8080:8080 -v untrace:/data -e TZ=Europe/London -e APP_USERNAME=me -e APP_PASSWORD=pick-a-password --restart unless-stopped ghcr.io/elliottmarter/untrace:latest
```

Change the username and password first: the container won't start without them. Then open
<http://localhost:8080> (or `http://<server-ip>:8080`) and log in. Images are published for
`amd64` and `arm64` (e.g. Raspberry Pi).

Or with Docker Compose, using the [docker-compose.yml](docker-compose.yml) in this repo (set
`APP_USERNAME` and `APP_PASSWORD` in it first):

```bash
docker compose up -d
```

Data lives in `/data/accounts.db` (SQLite) inside the container, so keep `/data` on a volume or
host folder. Re-importing a newer export is safe — existing accounts keep their status.
**Download tracker as CSV** on the Settings page exports everything.

### On Unraid

1. Open the Unraid terminal (`>_` icon, top right) and download the template:

   ```bash
   wget -O /boot/config/plugins/dockerMan/templates-user/my-untrace.xml https://raw.githubusercontent.com/elliottmarter/Untrace/main/unraid/untrace.xml
   ```

2. Go to **Docker → Add Container**, pick **untrace** from the *Template* dropdown,
   choose a **Username** and **Password** (both required), check the other settings and click **Apply**.

Data is stored in `/mnt/user/appdata/untrace/data`, so appdata backups include it. Unraid
shows when a new version is available; click **Update** on the container to get it.

### Updating

```bash
docker pull ghcr.io/elliottmarter/untrace:latest
docker rm -f untrace
```

then run the `docker run` command again (your data stays in the volume).

> **Upgrading from Account Cleanup?** Untrace is the same app under a new name. The image is now
> `ghcr.io/elliottmarter/untrace`; `ghcr.io/elliottmarter/account-cleanup` still gets every build, so
> existing containers keep updating. To switch, change the image name and keep your current
> container name, volume and Unraid appdata path. With Compose:
`docker compose pull && docker compose up -d`.

Version tags such as `:1.0.0` are published for tagged releases, if you'd rather pin a version.

### Settings (environment variables)

| Variable | Default | Purpose |
| --- | --- | --- |
| `TZ` | `UTC` | Time zone used to decide when the day changes (the "processed today" count resets) |
| `APP_USERNAME` | **required** | Username for the web UI login |
| `APP_PASSWORD` | **required** | Password for the web UI login. The container won't start without both |
| `BW_CLIENTID` / `BW_CLIENTSECRET` | *(unset)* | Bitwarden personal API key; turns on [Bitwarden sync](#bitwarden-sync-optional) |
| `BW_SERVER` | bitwarden.com | `https://vault.bitwarden.eu` for the EU cloud, or your Vaultwarden URL |
| `BW_LOCK_MINUTES` | `15` | Lock the vault again after this many idle minutes |
| `PUID` / `PGID` | `1000` / `1000` | User and group the app runs as; `/data` is chowned to them on start (Unraid: `99` / `100`) |

A login is always required, because the tracker holds a list of your accounts and usernames and, with
Bitwarden sync, can delete vault items. You sign in on the app's own login page and stay signed in on
that browser for 30 days, or until you click **Sign out** or change the username or password. The login
isn't encrypted on its own, so keep the port on your LAN or put it behind a reverse proxy with HTTPS.

### Bitwarden sync (optional)

Instead of uploading an export, the app can read your vault directly using the official
[Bitwarden CLI](https://bitwarden.com/help/cli/), which is bundled in the image. It works with
bitwarden.com, the EU cloud and Vaultwarden.

1. In the Bitwarden web vault go to **Settings → Security → Keys → View API key** and copy the
   `client_id` and `client_secret` into `BW_CLIENTID` and `BW_CLIENTSECRET` on the container.
   (For the EU cloud or Vaultwarden, also set `BW_SERVER`.)
2. Open **Settings**, type your master password and click **Unlock**.
3. Click **Sync now**. Only each login's name, website, username, folder and dates are copied in.
   Accounts you already track (from an earlier import) are matched by site and username and keep their status.
4. On an account's page, or on a finished card, **Delete from Bitwarden** moves that login to your
   Bitwarden trash, where you can still restore it for 30 days.

How it's handled:

- The API key only logs the CLI in. Your vault stays encrypted until you unlock it with your master
  password, which is passed straight to the CLI and never saved.
- The unlocked session exists only in memory. It's dropped after `BW_LOCK_MINUTES` without use, when you
  click **Lock**, or when the container restarts.
- The CLI returns full items, passwords included, to the app's process. The app keeps only the fields
  listed above and discards the rest straight away. Passwords, password history, 2FA seeds, passkeys,
  notes and custom fields are never written to the database, shown in the UI or logged.
- The only network traffic is between the bundled `bw` CLI and your own Bitwarden server (bitwarden.com,
  the EU cloud, or the `BW_SERVER` you set). The app itself makes no outbound requests and loads nothing
  from the internet.
- The CLI keeps its login and an encrypted copy of the vault in `/data/bitwarden`, like any Bitwarden client.
- While the vault is unlocked, anyone who can log in to the app can delete vault items, so use a strong
  `APP_PASSWORD` and don't expose the port to the internet. Requests coming from other websites are refused.
- Deleting only removes the entry from Bitwarden. It doesn't close the account on the website itself.

### Preparing your export

The app ignores passwords, but you shouldn't have to take its word for it. **It's recommended to
export as CSV and remove the passwords yourself, so none are ever uploaded to the app:**

1. In Bitwarden choose **Tools → Export vault** and pick **`.csv`** (not `.json`).
2. Open the file in Excel, LibreOffice Calc or a text editor and **delete the `login_password` and
   `login_totp` columns**. You can also delete `notes` and `fields`, which may contain secrets too.
   The app only needs `name`, `login_uri` and `login_username` (`folder` and `type` are optional).
3. Save it, still as CSV, and upload that file.
4. Afterwards, permanently delete both the original and the edited export (and empty the recycle bin).

The same applies to other password managers' CSV exports: keep the name, URL and username
columns and delete the rest.

### Security notes

- Bitwarden's unencrypted export contains your passwords in plain text. Strip them as described
  above, and delete the file after importing.
- Uploads are parsed in memory; the raw file is never written to disk.

## Build from source

```bash
docker build -t untrace .
```

Or without Docker:

```bash
pip install -r requirements.txt
DATABASE_PATH=./data/accounts.db python app/app.py
```

Every push to `main` builds and publishes `:latest` via GitHub Actions
([workflow](.github/workflows/docker.yml)); pushing a tag like `v1.2.0` also publishes `:1.2.0` and `:1.2`.
