# notedude-web — landing page specification

The public site for NoteDude: a single static page, `public/index.html`, plus journal posts in
`public/blog/`. This file holds final decisions only. The app's behaviour is specified in
[notedude2 `spec.md`](https://github.com/app-sciences/notedude2/blob/main/spec.md); this page
describes that app and must never promise anything it doesn't do.

## Hosting [WEB-HOST]

- Firebase Hosting, project `notedude-web`, serving `public/` as is: no build step.
- A push to `main` deploys to the live channel (`.github/workflows/deploy.yml`).
- A pull request gets its own preview channel, `pr-<number>` (`.github/workflows/preview.yml`).

## Page structure [WEB-PAGE]

In page order. Each section is reachable by its anchor.

| Anchor | Section | Must contain |
|---|---|---|
| (top) | Hero and demo | What NoteDude is, a link to the app (`https://app.notedude.app`), an animated demo of notes, tags and search |
| `#keys` | Keyboard reference | The app's keyboard map, grouped (see WEB-KEYS) |
| `#why` | Why this exists | The founder's story and the feature list |
| `#file-this` | Your AI's memory | How to file a chat through the MCP connector, with the endpoint `https://notedude2-mcp.web.app/mcp` |
| `#coming-soon` | The workbench | Ideas not yet built, each marked *coming soon* or *concept* and linked to its issue |
| `#blog` | Journal | Links to the posts in `public/blog/` |
| `#changelog` | What shipped | Releases newest first, each linked to its release or pull request |
| `#faq` | Questions | Short answers |
| `#donate` | Donate | Pay-what-you-want links (GitHub Sponsors, Buy Me a Coffee, PayPal) |

## Claims that must stay true [WEB-CLAIMS]

- **Keyboard map = the app.** Every key the page lists does what the app's spec says, in the
  state it says. When the app's shortcuts change, this page changes in the same release
  (notedude2 #245). Known pending changes: donate moves to `⌘D` / `Ctrl+D` (notedude2 #303).
- **Premium labels match the app.** Features the app gates behind `isPremium` (attachments, full
  Markdown) are labelled *premium*. At launch they are free for everyone; the page must not say
  NoteDude has no paid tier, and must not present premium features as paid-only while billing is
  not live (notedude2 #173).
- **Storage is honest.** Notes are stored in the user's NoteDude account in the cloud and sync
  across devices. The page must not call NoteDude local-first or offline-only, and must not
  promise unlimited storage (notedude2 #300).
- **Analytics is honest.** The page states no "0 trackers" claim while the app uses Google
  Analytics. The page itself loads no analytics script.
- **Not built means not claimed.** Anything not in the app's spec appears only in `#coming-soon`,
  marked as such. Features the app does not have (for example a `⌘K` palette before notedude2
  #312 ships, nested tags, fuzzy search) are not described as available.

## Contact [WEB-CONTACT]

`hi202606@notedude.app`, shown in the footer.
