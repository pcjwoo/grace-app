# Grace UMC Rockford app

A small web app for the Sunday bulletin, prayer requests, giving and church links.
There is nothing to install or build: GitHub Pages serves these files as they are.

| File | What it holds | How often it changes |
| --- | --- | --- |
| `bulletin.md` | This Sunday's order of worship and announcements | Every week |
| `links.md` | The Watch live button and the links on Prayer, Give and Connect | When a link changes |
| `info.md` | Sunday times, ways to give, I’m new here, our mission | When the church's own words or times change |
| `index.html` | The app itself | Rarely |

## Update the bulletin each week

Every Friday around 6 PM Central, a scheduled task copies that Sunday's Run Sheet into the app. It looks again on Sunday around
8:30 AM for late changes. It keeps anything you changed by hand. You can still edit the bulletin yourself at any time:

1. Open `bulletin.md` on GitHub and click the pencil (Edit).
2. Replace the text with this week's order, using the format below.
3. Click **Commit changes**. The app shows the new bulletin a few minutes later.

### Format

```
# Second Sunday after Christmas
Date: January 3, 2027
Message: Sermon title
Scripture: John 1:1-18

## We Gather

### Opening Hymn - 220 Angels from the Realms of Glory

### Call to Worship

The leader reads this line.

**Everyone reads this line in bold.**

## We Listen

### Scripture Reading - John 1:1-18 (NRSVue)
```

- `##` starts a part of the service. Each part gets its own tab at the top of the Bulletin screen, so keep the names short.
- `###` starts one line of the order.
- Text under a `###` line opens when someone taps it. Leave it empty if there is nothing to read.
- `####` adds a small heading inside that text, such as the parts of Holy Communion.
- Every week, keep the Mission Statement and the Grace-Style Welcome inside `### Welcome`, each under its own `####`
  heading. They are not separate lines of the order.
- List birthdays under `### Birthday celebration & Welcome Card (84576)`, one name to a line, each starting with `- `.
  They open when someone taps the title. The app adds the **Register attendance** button below
  the names.
- Write the week's words for the Passing of the Peace and the Invitation to the Offering after the dash, in quotation marks:
  `### Passing of the Peace - “Are you following the star?”`. They show in small type under the title, with nothing to tap.
- Write the leader's name for Children's Time the same way, without quotation marks: `### Children’s Time - Name`.
- `**bold**` is spoken together. A paragraph that is all bold also gets a colored bar beside it. `*italic*` is for refrains and instructions.
- Start each announcement with `- ` under `### Announcements`. The same list appears on the Home screen,
  with a number showing how many there are.

### Links the app adds for you

The words you type open first. The app puts the outside link below them.

- **Hymns.** Start with the number after the dash (`Hymn - 219 What Child Is This` or `Hymn - UMH 219 - What Child Is This`). Numbers up to 862 open the
  United Methodist Hymnal on Hymnary.org, and 2001 to 2284 open The Faith We Sing. Numbers from 3001 to 3191
  (Worship & Song) open a Hymnary.org search for the title. Hymnary.org does not show the words of hymns still under
  copyright. If you leave the words out, the app shows the hymn's number and hymnal instead.
- **Scripture.** Paste the reading under `Scripture Reading -` and its reference, verse numbers included. The app adds a
  Bible Gateway button only when there is no reading under it. Add the version in parentheses, such as
  `(CEB)` or `(NRSVue)`.
- **Anything else.** Write `[words to tap](https://address)`.

Only paste hymn words into the bulletin when the hymn is in the public domain or your church license covers posting
them online.

## Put the app on the church website

Turn on GitHub Pages first: **Settings > Pages > Deploy from a branch > main > / (root) > Save**.

The app is on two pages of the website, `/app` and `/bulletin` (older QR codes point there). Both use the same code. To change
it, delete everything in the page's code widget and paste this:

```html
<style>
  /* On this page only: hide the website's footer, and leave no space around the app. */
  .page-footer { display: none !important; }
  .content-wrapper .grid-row { padding-top: 0 !important; padding-bottom: 0 !important; }
</style>
<script>
(function () {
  // Hide blank text boxes left on the page, so the app sits right under the menu.
  document.querySelectorAll('.content-wrapper .textWidget').forEach(function (box) {
    if (!box.textContent.trim() && !box.querySelector('img, video, iframe')) box.style.display = 'none';
  });
  // Open the website's own form when someone taps Register attendance.
  function show(id) {
    if (window.WebPlatform && WebPlatform.Popups) WebPlatform.Popups.show(id);
    else setTimeout(show, 300, id);
  }
  addEventListener('message', function (e) {
    if (e.origin !== 'https://pcjwoo.github.io' || !window.WebPlatform || !WebPlatform.Popups) return;
    e.stopImmediatePropagation();  // an older copy of this script, if one is left on the page, stays quiet
    if (e.data === 'grace-app:hello') e.source.postMessage('grace-app:ready', e.origin);
    else if (e.data && e.data.graceAppPopup > 0) show(Number(e.data.graceAppPopup));
  });
  var popup = location.hash.match(/^#popup-(\d+)$/);
  if (popup) {
    history.replaceState(null, '', location.pathname);
    addEventListener('load', function () { show(Number(popup[1])); });
  }
})();
</script>
<iframe src="https://pcjwoo.github.io/grace-app/" title="Grace UMC app"
  style="display:block; border:0; width:min(100vw, 640px); max-width:none; margin:0 calc(50% - min(50vw, 320px)); height:calc(100vh - 60px); height:calc(100svh - clamp(60px, 10vw, 84px)); min-height:420px;"></iframe>
```

The style lines hide the website's footer on that page only, so the app fills the screen. The script hides blank text boxes
above the app and lets the **Register attendance** button open the website's own form on top of the app. When someone opens
the app at its GitHub address, the button goes to `/app#popup-17`, and the same script opens the form there.

The website's editor seems to keep an older copy of the style and script after new code is pasted. If the widget has separate
CSS or JavaScript boxes, empty them. A copy left there does no harm: the new script keeps it quiet.

The code fills the phone screen below the website menu and stays 640 pixels wide on a computer. Put it alone in the
widget, with no line breaks (`<br>`) before it.

Add `#bulletin`, `#prayer`, `#give` or `#connect` to the end of the address to open the app on that screen.

To put the app on a phone's home screen, open the GitHub Pages address itself (not the page on the church website)
and choose **Add to Home Screen**.
