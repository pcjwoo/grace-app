# Notes for updating this app

The format of `bulletin.md`, `links.md` and `info.md` is in `README.md`. These are the pastor's standing choices for the weekly bulletin.

## Every week

- The order of worship comes from that Sunday's Run Sheet, in the Run Sheet folder on the pastor's Google Drive.
- `### Welcome` is one line of the order. The Mission Statement and the Grace-Style Welcome go inside it, each under a
  `####` heading, even when the Run Sheet lists them as separate titles. Carry their words over from the week before
  unless the Run Sheet changes them.
- The next line is titled `### Birthday celebration & Welcome Card (84576)`, exactly so. Birthday names go under it as a
  `- ` list, so they open when the title is tapped. Replace the names each week, and leave it empty when there are none.
  The app adds the Register attendance button below the names by itself, as long as the title says "Welcome Card". It opens
  the church website's popup number 17 through the script in the embed code, or `/app#popup-17` when the app is open at its
  GitHub address.
- The words in quotation marks after `Passing of the Peace -` and `Invitation to the Offering -` in the Run Sheet go on
  that same line in `bulletin.md`, with the quotation marks. The app shows them in small type under the title, in the same row and not as a toggle.
- The name after `Children’s Time -` in the Run Sheet goes on that line and shows the same way, without quotation marks.
- The Run Sheet's `Pastoral Prayer & The Lord’s Prayer` is titled just `### The Lord’s Prayer`, with the Lord's Prayer
  under it. Leave the pastoral prayer out.
- Hymns open their words first, with the outside link below them. Scripture shows the reading with no Bible Gateway
  button, so always paste the reading in, ending with "This is the Word of God..." and "Thanks be to God!" as two paragraphs.
- Commit to `main`. GitHub Pages publishes it, and the church website's `/app` and `/bulletin` pages show it in an iframe.
  Keep both pages working: older QR codes point to `/bulletin`.

## Links

- One tap should reach the thing itself. The prayer form and Tithe.ly are shown inside the app, and Join on Zoom opens the
  meeting. Do not link to a church website page that only holds another button.

## Design

- Rose and charcoal from the church logo are the base. The rainbow from the homepage banner is the accent: the painted edge
  on Home, the thin line above the tabs, EVERYONE!, and the six words Love Boldly, Serve Joyfully, Lead Courageously.
- Bright rainbow colors are for shapes only. Words use the deeper versions (`--r1` to `--r6`), which have a contrast of at
  least 4.5 to 1 on white.
- Each screen should fit a phone without scrolling until someone opens a line: about 604 pixels tall and 390 wide inside the
  church website. The prayer form and an opened line are the exceptions.
- Home has no buttons that repeat the tabs at the bottom.
- The welcome under "Grace is for EVERYONE!" on Home always shows in full, with nothing to tap.

## Keep in mind

- This repository is public, and deleted text stays in its history. Leave out names and health details from prayers.
- Hymns under copyright need a line below the words with the writer, the copyright holder and the CCLI song number.
