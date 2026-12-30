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

## Run Sheet updates

Two scheduled tasks bring the app up to date with the Run Sheet: Friday evening for the Sunday two days later, and Sunday
morning for that same day, because the Run Sheet often changes over the weekend. The pastor asked for both, so they commit and
push to `main` without asking. Both follow the same steps, so Sunday usually changes only a line or two.

1. Pull first. Work out the date of the coming Sunday in Central time. On a Sunday morning, that is today.
2. Find the Run Sheet titled exactly `Run Sheet - January 10th, 2027` (that Sunday's date). Drive's search also returns other
   dates, so compare the title and the date at the top of the document. Skip "Copy of ..." files, which hold only titles, and
   sheets with a time in the title, which are for other services. If it is not in the folder itself, look in its subfolders.
3. If there is no such Run Sheet, change nothing and tell the pastor.
4. Read the whole document and update `bulletin.md` by the rules under "Every week":
   - **The app still shows an earlier Sunday.** Start a new bulletin from the Run Sheet. Carry over only the Mission Statement,
     the Grace-Style Welcome and the wording of the standing titles. Clear last week's birthdays, announcements, quoted
     words and names. Use the name of that Sunday in the United Methodist calendar as the title.
   - **The app already shows the coming Sunday.** Change only what is different, line by line.
5. Keep what the pastor changed by hand. `git log -p bulletin.md` shows every change. Look at all commits after the last
   `Run Sheet:` commit for an **earlier** Sunday (for January 3, 2027, all commits after `6ff98de`). In that stretch, a line
   changed by any commit that is not a `Run Sheet:` commit is the pastor's wish, whoever's name is on it: some were typed on
   GitHub and some were asked for in chat. If the Run Sheet says something else on one of those lines, the app's words stay, and
   the report names the difference. Lines that came only from the Run Sheet follow the Run Sheet when it changes.
6. A blank in the Run Sheet never erases words already in the app for that Sunday.
7. Hymns: add the words when they are in the public domain or the Run Sheet holds them. Otherwise leave the words out, so the app
   shows the number, and say so in the report.
8. Check the result on a phone-sized screen, commit as `Run Sheet: January 10, 2027`, push, and confirm it is live.
   Commit nothing when nothing is different. If the live app is broken afterwards, put the last working version back.
9. Never change the Run Sheet or anything else on Drive.
10. Report in Korean: what was added, what was kept because the pastor had changed it, and what is still blank.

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
