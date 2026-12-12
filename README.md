# Birchline Courier booking page

A single-file booking page for a Saturday parcel run between Winnipeg and Kenora.
Everything lives in `index.html`. There is no build step and nothing to install.

## Before you publish

Open `index.html` and edit the `CONFIG` block near the bottom:

- `contact`: replace the placeholder phone and email with your own.
- `sizes`: parcel prices and cargo units.
- `capacityUnits`: cargo units per run (default 20).
- `maxDeclared`: maximum declared value in dollars (default 1000).
- `booked`: units already sold on a run, for example `"2026-12-19|WK": 6`. Update by hand.
- `termsVersion`: change it whenever you change the terms text.

The terms of service in the page are a plain-language draft. Have a lawyer review them.

## Publish for free on GitHub Pages

1. Create a public repository on GitHub, for example `birchline-courier`.
2. Add `index.html` and `README.md` (Add file, then Upload files, then Commit).
3. Open Settings, then Pages. Set Source to "Deploy from a branch", Branch to `main`, folder to `/ (root)`, and Save.
4. After about a minute the page is live at `https://YOUR-USERNAME.github.io/birchline-courier/`.

## Known limit

Submitting the form shows a booking record that the sender copies and texts or emails to you.
The page does not send anything by itself. To get an email for each booking, connect the form to a
free form service such as Formspree or Web3Forms.
