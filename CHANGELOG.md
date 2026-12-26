# Portfolio update - 24 December 2026

Everything here is the full file, ready to copy over your repo. Nothing was pushed to your GitHub.

**How to use it:** copy everything in this folder except `project-readmes/` into your `portfolio` repo, replacing the files that are already there. `project-readmes/` is for your other repos.

## Before you push - three placeholders to fill

1. **Demo video link.** In `index.html`, find `data-placeholder="demo-video"` (the "Watch demo" button on the featured project). Replace the `href="#"` with your unlisted YouTube link to the 6-minute cut.
2. **CV file.** The hero button points to `assets/Mahmoud-Abdallateef-CV.pdf`. Drop your PDF in `assets/` with that exact name, or change the `href` to whatever you call it. Until the file is there, the button downloads nothing.
3. **Screenshot.** The featured card looks for `assets/facebook-feed.png`. Add a screenshot of the feed with that name and it appears automatically; until then the card shows a plain placeholder panel. 1200x900 or wider looks best.

## Files in this folder

| File | What to do with it |
|---|---|
| `index.html` | Replace your current one |
| `style.css` | Replace your current one |
| `assets/favicon.svg`, `favicon-32.png`, `apple-touch-icon.png`, `og-image.png` | New folder, add as is |
| `README.md` | New, for the portfolio repo itself (optional) |
| `project-readmes/` | Not part of the site - one README per project repo, see the last section |

Delete `todo.md` from the repo. It is an internal work file and it is public right now.

## What changed on the page

1. **Facebook clone is now the lead project.** A full-width featured card above the grid: screenshot slot, a one-paragraph description of what it actually does (posts with photo and video uploads, threaded comments, reactions, friendships, groups, pages, blocking, real-time chat over WebSockets and a notification bell), the stack as tags, and two buttons - Watch demo and View code.
2. **Download CV button** next to Hire Me in the hero.
3. **Percentage skill bars are gone.** Replaced by three cards: Backend, Frontend, Tools. Git, REST APIs, OOP and WebSockets are now visible, which is what job ads actually ask for.
4. **Footer year** 2025 to 2026.
5. **Link previews and favicon.** Added meta description, canonical, Open Graph and Twitter tags with a generated 1200x630 preview image (your own photo), a favicon in SVG and PNG, an Apple touch icon, and Person structured data for Google.
6. **Phone** now reads `+20 128 050 6474` in About and Contact, so anyone outside Egypt can dial it.
7. **"Elgharbia" changed to "Gharbia"** in About and Contact.
8. **The hero sentence no longer claims "modern front-end technologies".** It now says what you actually use: JavaScript, Bootstrap and jQuery.
9. **Project cards rewritten** from each repo's real code (for example the storefront now mentions Paymob checkout, the invoices system mentions Excel export and Chart.js reports, the blog mentions Livewire). The tech tag is pinned to the bottom of each card so the row lines up.
10. **Bug fix:** clicking a link with `href="#"` (the logo) used to throw a JavaScript error; it is guarded now.

## Judgement calls

- **Skills lists:** I only listed what your CV or your repos support. I put WebSockets (Reverb) under Backend because your facebook repo uses it. Docker is not listed even though that repo has a Dockerfile - add it if you use it.
- **No live demo links** were invented for the older projects. They stay code-only.
- **The featured card has no fake screenshot.** It shows a placeholder panel rather than a broken image.
- **og-image.png** is generated from your own photo, so it is safe to publish.

## Project READMEs

`project-readmes/` holds one README per repo, written from what each repo actually contains, with the repo name in the first line. Copy each one into its repo as `README.md`, replacing the stock Laravel README. That is the single cheapest credibility fix on GitHub: right now a hiring manager opening `Blog-Project` sees Laravel's own framework README.

- `facebook.md`
- `ecommerce-storefront.md` (E-commerce-Project-Interface)
- `ecommerce-dashboard.md` (E-commerce-Project-Dashboard)
- `invoices.md` (Invoices-Project)
- `blog.md` (Blog-Project)
- `laravel-api.md` (Laravel-api)
- `php-native-ecommerce.md` (E-commerce-Project-php-native)
- `php-native-api.md` (API-PHP-native)
- `crud-oop.md` (CRUD-OOP)

## Correction, Dec 24

The featured card first said chat and notifications were both real-time over WebSockets. That was wrong for notifications: `nav.blade.php` fetches the unread count on page load and then every 30 seconds. Only the messenger broadcasts over Reverb (Echo events for sent, read and typing). The card now reads "real-time chat over WebSockets and a notification bell".

## Dec 26

The Watch demo button pointed at `#` and looked broken. It now hides itself until a real link is in its `href`, so publishing today shows only View code. Paste the unlisted YouTube URL into that `href` and the button reappears.

## Dec 26, later

He chose his own Google Drive link for the demo, so the button now points at the full 79-minute recording and reads "Watch full walkthrough" rather than "Watch demo" - a button promising a demo should not open an hour and a quarter. Swap the href to a shorter cut whenever he has one; the label can go back to "Watch demo" then.

## Dec 26, CV button removed

He asked for the Download CV button to come out, so it is gone from the hero. The hero now has Hire Me and View Projects only. If he wants it back later, the button is one anchor: point it at the PDF wherever it lives.

## Dec 26, feed image

`assets/facebook-feed.png` is now a designed cover for the walkthrough (play glyph, "79 minutes", stack chips) instead of an empty panel. It is not a screenshot and does not pretend to be one. If he takes a real screenshot of the running feed, drop it in at the same path and it replaces this with no code change.
