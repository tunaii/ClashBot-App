# Reqify

Android app for rooted cloud phones.

**Download:** the file `Reqify-….apk` in this repo. Later versions install by themselves when you open the app.

## Functions

- **Manage IDs**
  - **ID Changer**: switches to another account ID. In the window above the game, arrows choose the account before or after,
    only *Confirm* loads it
  - **Join/Leave Clan**: *Join* lets every account join the first clan of your list that has a place. If a clan is *Invite only*,
    the account sends a request to join, which the clan has to accept. *Leave* lets the accounts leave their clan
  - **Game Cleanup**: opens the free chests, the Hoggy Bank and the card packs of your accounts, never with gems, and collects the star
    bonus. *Close dialogues* also closes the Gold Pass offer and goes through the dialogues of the card event, the new forge and the clan
    capital. It never buys anything. The dialogue of the clan capital gives the capital gold of the account to an upgrade once
  - **ID Settings**
    - **Insert Consent Agreement**: stops the privacy pop-up in the game
    - **Game Language**: sets the game to Chinese or English in all your accounts, without opening it
    - **Name Change**: gives your accounts new names (numbered, the same for all, or from a list), only when the change is free.
      It cannot be undone, and the game allows the next change after 7 days
- **Auto Request**: requests troops for your accounts, any troops or the ones you choose (also from an army link). Troops that are
  already in the clan castle are removed first, so new ones can be donated
  - **Req & Stay**: the accounts stay in their clan
  - **Join & Stay**: the accounts join the clan of your clan tag in the first round and stay there. An account that is in another
    clan leaves that clan for this. If the clan is *Invite only*, the account sends a request to join and requests troops soon after it
    was accepted
  - **Req & Leave**: joins the clan of your clan tag, requests troops and leaves as soon as the clan castle is full or the
    waiting time you set is over. An account that is in another clan leaves that clan for this and does not go back
  - **FIX CC Slice**: uses up an active Clan Castle Slice with short attacks before the requests, or alone. Replaces the army and
    the second saved recipe, costs gold and some trophies
  - **Slow Phone**: gives the game twice as much time
- **Auto Donation**: coming soon

While a function is running, the upper left corner of the game shows the progress, for example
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
- Auto Request (with FIX CC Slice), Join/Leave Clan, Name Change and Game Cleanup read the screen while they are running, like a screen recorder. Nothing is stored or sent, only errors are saved as
  screenshots on the phone (`/sdcard/Reqify_screens`).
- This app is not made or supported by Supercell.
