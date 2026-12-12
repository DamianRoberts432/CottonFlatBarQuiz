# Cotton Flat Bar Quiz

Raspberry Pi Flask quiz. The Pi broadcasts the "Cotton Flat Bar Quiz" Wi-Fi itself and phones get the menu as a sign-in popup.

## Raspberry Pi setup

The Flask app listens on port `5000` and is started by systemd from:

```text
/home/d/CottonFlatBarQuiz/Quiz.py
```

Quiz data, including per-PIN answer progress, is stored locally in:

```text
/home/d/CottonFlatBarQuiz/quiz.db
```

You can override the database location at runtime with the `COTTON_FLAT_DB_PATH` environment variable. If the database file does not exist yet, the app creates it automatically.

Install the dependency:

```bash
python3 -m pip install flask
```

Run manually for testing:

```bash
cd /home/d/CottonFlatBarQuiz
python3 Quiz.py
```

Check the service health endpoint:

```bash
curl http://127.0.0.1:5000/health
```

Expected response:

```json
{"ok":true,"service":"CottonFlatBarQuiz"}
```

## Start and manage the services

After installing or changing the service files:

```bash
sudo systemctl daemon-reload
sudo systemctl enable cotton-flat-quiz-update.service
sudo systemctl enable cotton-flat-quiz.service
sudo systemctl restart cotton-flat-quiz.service
```

`restart` stops the currently running Flask process and starts a fresh one. The main service depends on the update service, so the update step runs before the quiz service when systemd starts the dependency chain.

Useful diagnostics:

```bash
systemctl status cotton-flat-quiz.service --no-pager
journalctl -u cotton-flat-quiz.service -n 100 --no-pager
journalctl -fu cotton-flat-quiz.service
curl http://192.168.4.1:5000/health
```

To force a code update immediately:

```bash
sudo systemctl restart cotton-flat-quiz-update.service
sudo systemctl restart cotton-flat-quiz.service
```

## Routes

- `/` — Flask menu
- `/health` — machine-readable health check
- `/quiz` — take the quiz
- `/answers` — community answers
- `/submit-question` — submit a question
- `/gold-users` — participant leaderboard by drink-token progress
- `/games` — games menu
- `/games/dopewars` — text-based Dopewars game
- `/games/drawing` — Drawing with Friends
- `/tv` — full-screen TV display (Dopewars high scores, or the drawing game while a round runs)
- `/admin` — host administration, split into tabs: Players & Tokens, Questions (search, 25 per page), Submissions, TV Screens & Ads, Games & Prompts
- `/advertise` — patrons upload an ad picture for the TV (shows CashApp $Drob432 and prices)

## Wi-Fi hotspot (Pi, no ESP32)

One of the Pi's Wi-Fi cards broadcasts the open network **Cotton Flat Bar Quiz** and the Pi is `192.168.4.1` on it; the other stays connected to the bar's internet, so Raspberry Pi Connect keeps working. The built-in Wi-Fi is the hotspot unless it is the one on the internet, then the USB dongle is (or name it: `sudo bash setup-hotspot.sh wlan1`). Older hotspot settings on the Pi are replaced. Set it up once, from the repo folder on the Pi:

```bash
sudo bash setup-hotspot.sh
```

The script refuses to run if the hotspot card is the Pi's only internet connection. Unplug the ESP32 afterwards so two networks don't share the same name.

Phones on the hotspot share the dongle's internet, so Android shows **Connected** instead of "No internet". Only the phones' "is there internet?" check sites (Android, iPhone, Windows, Firefox) point at `192.168.4.1`, and the quiz also listens on port 80 (`PORTAL_PORT=80` in `cotton-flat-quiz.service`). A phone's "is there internet?" check is redirected to `http://192.168.4.1/`, so the sign-in popup opens the main menu. Once the phone opens any quiz page, its next check gets a success reply, so the popup shows **Done** and the phone stays connected.

`esp32_portal.ino` is the old ESP32 version of this and is no longer needed.

## Games

The Flask app includes a games menu at:

```text
http://192.168.4.1:5000/games
```

The first game is a Python text-based Dopewars implementation at:

```text
http://192.168.4.1:5000/games/dopewars
```

Players trade across NYC locations with day-by-day price changes, travel events, bank/debt actions, and a final score after day 30.

### Drawing with Friends

`/games/drawing`: sign in with your name and PIN and tap **Join the Game**. Any player at the table taps **Start Round**: everyone gets the same random prompt, 10 seconds to get ready and 90 seconds to draw (drawings auto-submit). The TV and phones then show the drawings numbered, and everyone at the table votes on their phone for a favourite that isn't their own; voting closes when everyone has voted or after 45 seconds. The drawing with the most votes earns its artist 1 point (ties all score). People who join while a round is running play from the next round, and each new player resets everyone's score to 0. **Admin > Games & Prompts** has **End Current Drawing Round** for stuck rounds and the prompt list, where the host can add, edit and delete prompts. Players can suggest prompts from the bottom of the drawing page; suggestions wait on that tab until the host adds or deletes them. Only the last 10 rounds' drawings are kept in `quiz.db`.

## TV display

Plug a TV into the Pi's HDMI. `sudo bash setup-hotspot.sh` also sets the desktop to open `http://127.0.0.1:5000/tv` in its own maximised window at every login, so the taskbar stays usable. To open it right now:

```bash
chromium-browser --app=http://127.0.0.1:5000/tv --start-maximized &
```

On newer Raspberry Pi OS the browser command may be `chromium` instead of `chromium-browser`. To stop it opening at login: `rm ~/.config/autostart/quiz-tv.desktop`.

The TV rotates Dopewars high scores, Drawing with Friends scores and MVPs (most visits) every 12 seconds, and switches to the drawing game during a round. **Admin > TV Screens & Ads** can rename, hide or clear each board, remove single Dopewars scores, and add message screens. Ads uploaded at `/advertise` wait there until the host checks CashApp for payment and taps **Paid: Approve**. A $25 company ad then stays on the TV for 2 months, a $5 shoutout for 1 week, and each one drops off by itself when its time is up. Ad pictures (PNG, JPG, GIF or WebP, up to 3 MB) are stored in `quiz.db`, so they survive updates. **Play as Host** on the admin page lets the host take the quiz and play the games, and the player table has **Rename** for fixing names, **Set New PIN** for players who forgot theirs, **Give Tokens** for adding drink tokens by hand, and **Delete Player**. The table shows each player's PIN once they have signed in again after this update (older PINs are stored scrambled and can't be read). Phones on the quiz Wi-Fi stay signed in: the Pi remembers each phone's Wi-Fi address when its player signs in, and forgets it when they tap **switch player**. Readable PINs and remembered phones are kept outside the repo in `~/.cotton-flat-quiz-players.json`, not in `quiz.db`.

## HELP button

The top of the menu and of the name-and-PIN sign-in page has a red **HELP** button for anyone who needs staff; it works without signing in. Pressing it alerts staff straight away, then the page offers optional quick taps (what's wrong, where they are, their phone number) and a **Cancel: I pressed it by mistake** button; every change is sent to staff too. The TV shows a flashing red "Someone has asked staff for help" bar while any HELP is open (until staff tap Handled or it is cancelled), without the name, problem or place.

- **Staff Alerts page** (`/staff`, needs the admin code): open it on your phone while it's on the Cotton Flat Bar Quiz Wi-Fi and tap **Tap to turn on alarm sound** once. It beeps and vibrates while anyone is waiting, until you tap **Handled**. Phones pause web pages when the screen locks, so keep it open with the screen on.
- **Texts** (free): **Admin > Help Alerts** lists the alert numbers; add a name, number and carrier for each. The Pi emails each number's carrier text address through a Gmail account, using the Pi's dongle internet. Set the Gmail address and an App Password (myaccount.google.com/apppasswords, needs 2-Step Verification) under **Text Sender**, then tap **Send Test Text**. AT&T turned off its text address in 2025, so AT&T numbers only get the Staff Alerts page. Numbers and the Gmail login are saved in `~/.cotton-flat-quiz-help.json` on the Pi, outside the repo.

## ESP32 secrets

Keep `wifi_secrets.h` local and do not commit credentials.
