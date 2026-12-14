# Card Offers on your iPhone

The page is https://amgreen2.github.io/CardOffers/

## Update the shortcut you already have

You do not rebuild the whole shortcut. If Setup says a new version is available, reload the page first. Copy shortcut script then fetches the current script instead of a stale saved copy. `Capture Only` and `Capture and add all` match regardless of capitalization.

1. Add **Choose from Menu** as the first action. The three choices are `Capture only`, `Capture and add all`, and `Capture with debug`. Capitalization does not matter. Leave **Run JavaScript on Webpage** and everything under it below the menu, not inside only one choice.
2. On this page, tap **Setup**, then **Copy shortcut script**. Replace the old JavaScript with that new line.
3. The line ends with `("capture")`. Delete the word `capture`, keep the quotes, and put the menu’s **Chosen Item** inside the quotes.
4. Leave Copy to Clipboard, Get Dictionary, the `summary` value, and Show Notification as they are.

**Capture only** reads the offers. **Capture and add all** presses Add, Add to Card, Enroll, +, or Activate on offers that are not added yet, up to 12 per run, then reads the page. Run it again for the rest. It does not press See all, Show more, or a whole offer tile, because on Chase that tile can open the offer. If the page changes, go back to the list and run it again. **Capture with debug** reads the offers and includes a sanitized page report. The notification says “Debug included — paste the clipboard to Builder.” Then open this page, tap Import, and use **Copy debug report**. You can still add `?cardoffersdebug=1` to the bank address instead.

When a page does not show the card, pick the card once. The next import of that same page uses that card. Change or forget the match under **Cards → Remembered pages**. The bank’s account id is not saved.

It reads offers from a bank page you already have open in Safari. It does not ask for your password, and it does not send the offers anywhere. Your cards show up here only after you import a capture. This site does not contain your card numbers.

## If that address does not load yet

The repository is already public: [github.com/amgreen2/CardOffers](https://github.com/amgreen2/CardOffers). Pages still has to be turned on, and the files have to be on the `main` branch.

On your iPhone, in Safari:

1. Open [github.com/amgreen2/CardOffers](https://github.com/amgreen2/CardOffers) and sign in.
2. If the file list is empty, tap **Add file**, then **Upload files**. Upload `index.html` (same contents as `CardOffers.html`). Commit to the `main` branch.
3. Open the repository **Settings**.
4. Tap **Pages**.
5. Under **Build and deployment**, choose **Deploy from a branch**.
6. Branch: **main**. Folder: **/ (root)**. Save.

The live page is https://amgreen2.github.io/CardOffers/ .

Bookmark that page. Tap Share → **Add to Home Screen** → name it **Card Offers**. Always import and search from that icon. A normal Safari tab keeps a separate copy of the saved offers.

## Allow the script

1. Open the **Settings** app → **Shortcuts** → **Advanced**.
2. Turn on **Allow Running Scripts**.

The first time you run the shortcut on a bank site, tap **Allow**. That lets it read the offers page. It does not receive your password.

## Create the shortcut once

1. Open **Shortcuts** → **+**. Name it **Card Offers Capture**.
2. Open the shortcut’s details (the **i** or sliders). Turn on **Show in Share Sheet**. Under **Receive**, leave only **Safari web pages** checked.
3. Add **Run JavaScript on Webpage** as the first action. Delete the sample code.
4. On the Card Offers page, tap **Setup** → **Copy shortcut script**. Paste that one long line into the JavaScript action. It starts with `completion(new Function`.
5. Add **Copy to Clipboard**. Set its input to the JavaScript result, not Shortcut Input.
6. Add **Get Dictionary from Input** (same JavaScript result), then **Get Dictionary Value** with key `summary`.
7. Add **Show Notification**. Title: `Card Offers`. Body: that dictionary value. Tap **Done**.

Run it from Safari’s Share button, not from inside the Shortcuts app.

## Each week

1. In Safari, sign in yourself and open that card’s offers. On Chase, open **See all** or **All offers**. On Amex, tap **Show more** until it stops. On U.S. Bank, open **Cash-back deals**, then **View all deals**, and scroll.
2. Tap **Share** → **Card Offers Capture**.
3. Open the **Card Offers** icon → **Import** → **Import copied offers**. If it asks which card, tap the last 4 it found, or type the bank and the last 4. You can add a short name.
4. Repeat for each card before you copy something else. For a second Chase login, sign out and sign in again yourself.
5. Open **Cards**. Each one you captured should say **Updated today**.

Search examples: `cvs`, `walgreen`, `bath and body`. **Soon** means it expires within 3 days. Expired offers are hidden until you tap to show them. **Not added** means you still tap Add on the bank’s site yourself.

**Export backup** on the Cards tab saves a JSON file to Files. Import that file to restore. Deleting the home-screen icon deletes the offers stored in it.

## If a capture finds nothing

Import it anyway. An empty capture does not erase saved offers. Then **Setup** → **Copy debug report**. That file is tags, classes, and short text, with passwords and full account numbers removed. Read it, then send it with the bank name (not your full card number) so the reader can be updated.

To force a report when some offers were found, add `?cardoffersdebug=1` in the address bar before any `#`, run the shortcut, and save the debug report again.

The script does not tap the page. On Chase, tapping an offer yourself can add it.
