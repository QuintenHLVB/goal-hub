# Goal Hub

A private hub for goals, habits, date nights, trips, money, and weekly reviews.

This public repository holds the page only. It contains no personal information.
Your entries live in two **private** repositories that only your access keys can open:

| Repository | Visibility | Holds |
| --- | --- | --- |
| `goal-hub` | Public | The page (these files) |
| `goal-hub-private` | Private | Professional and Self goals, your habits, your private reviews |
| `goal-hub-shared` | Private | Relationship, Dad, and Money goals and trips that you both edit, plus a copy of your shared calendar's event titles and times |

## Set up (about 10 minutes, once)

### 1. Make the three repositories
Go to https://github.com/new three times. Use the exact names above, the visibility shown, and turn on **Add README** for the two private ones.

### 2. Publish the page
1. In `goal-hub`, choose **Add file**, then **Upload files**. Drag in every file from this folder and commit.
2. Open **Settings**, then **Pages**. Under **Branch** choose `main` and `/ (root)`, then **Save**.
3. After a minute or two your hub is live at `https://YOUR-USERNAME.github.io/goal-hub/`.

### 3. Make your key
1. Open https://github.com/settings/personal-access-tokens/new
2. Name it `Goal Hub (me)` and choose an expiration date.
3. Under **Repository access** choose **Only select repositories**, then pick `goal-hub-private` and `goal-hub-shared`. Nothing else.
4. Under **Permissions**, add **Contents** and set it to **Read and write**.
5. Generate the key and copy it. GitHub shows it once.

### 4. Make your partner's key
Repeat step 3 from your own account. Name it for your partner and pick **only** `goal-hub-shared`.
Your partner does not need a GitHub account, and that key cannot open your personal areas.

### 5. Connect each device
On a phone, open the hub and add it to the home screen **first**, then open it from there.
Choose **Connect to GitHub**, then enter your first name, the GitHub username that owns the repositories, and the key.

### 6. Connect your calendar
`goal-hub-shared` contains a small job that copies event titles and times (nothing else) from Google Calendar about once an hour.
1. On a computer, open Google Calendar settings and choose your calendar on the left.
2. Under **Integrate calendar**, copy **Secret address in iCal format**. If you don't see it, the calendar's owner needs to copy it.
3. In `goal-hub-shared`, open **Settings**, **Secrets and variables**, **Actions**, then **New repository secret**.
4. Name it `CALENDAR_URLS` and paste the address as the value. For more than one calendar, put each address on its own line. Everyone with a key to this repository can see those events in the hub.
5. Open the **Actions** tab, choose **Calendar**, then **Run workflow** to load it right away.

To put a trip on your calendar, open it in the hub and choose **Add to Google Calendar**.

## Good to know
- Treat a key like a password. If a phone is lost, delete its key on GitHub and that device stops syncing. Entries already saved on it stay there.
- When a key expires, the hub says **Key needed**. Make a new one and use **Settings, Replace key**.
- Every save is a commit, so older versions of your data stay in each private repository's history.
- Other GitHub Pages sites under the same username can read this page's browser storage, including the key. Only publish code you trust on that account.
