# Reqify

Android app for rooted cloud phones.

**Download:** the file `Reqify-….apk` in this repo. Later versions install by themselves when you open the app.

## Functions

- **Manage IDs**
  - **ID Changer**: switches to another account ID. In the window above the game, arrows choose the account before or after,
    only *Confirm* loads it
  - **Insert Consent Agreement**: stops the privacy pop-up in the game
  - **Name Change** and **Game Cleanup**: coming soon
- **Auto Request**: requests troops for your accounts, any troops or the ones you choose (also from an army link). Troops that are
  already in the clan castle are removed first, so new ones can be donated
  - **Req & Stay**: the accounts stay in their clan
  - **Join & Stay**: the accounts join the clan of your clan tag in the first round and stay there. An account that is in another
    clan leaves that clan for this
  - **Req & Leave**: joins the clan of your clan tag, requests troops and leaves as soon as the clan castle is full or the
    waiting time you set is over. An account that is in another clan leaves that clan for this and does not go back
  - **FIX CC Slice**: uses up an active Clan Castle Slice with short attacks before the requests, or alone. Replaces the army and
    the second saved recipe, costs gold and some trophies
  - **Slow Phone**: gives the game twice as much time
- **Auto Donation**: coming soon

While Auto Request, FIX CC Slice or the ID Changer is running, the upper left corner of the game shows the progress, for example
*ID 40 · 37/50*: account 40, the 37th of 50.

A running task goes on by itself after a restart of the phone. *Stop* or *Close* ends it for good.

## You need

- Android with root access
- Screen 720 x 1280, DPI 320
- Your own account folders in `/sdcard/<folder>/<ID>/shared_prefs`

## Please note

- Bots are against the rules of the game. **Your account can get banned.** Use it at your own risk.
- The account folders contain login data. Never share them. Keep a copy: a switch replaces the account that is loaded in the game.
- The app only uses the internet to read files from this repo: updates and the "Deny all" answer (`usercentrics.xml`).
- Auto Request (with FIX CC Slice) reads the screen while it is running, like a screen recorder. Nothing is stored or sent, only errors are saved as
  screenshots on the phone (`/sdcard/Reqify_screens`).
- This app is not made or supported by Supercell.
