# JH Eisenach – Google review signature

Hosts the images for the Google review card used in the Gmail signature of the
Jugendherberge Eisenach. The card links to the hostel's Google review page. Below it,
a quiet grey line ("Etwas hat nicht gepasst? Schreiben Sie uns hier.") opens an email
to Eisenach@jugendherberge-th.de; only the word "hier" is a link.

| File | Purpose |
| --- | --- |
| `jh-eisenach-review-widget.html` | The signature card. Open it in Chrome, press Ctrl+A, Ctrl+C and paste it into Gmail's signature editor. |
| `assd.txt` | The same card as plain HTML code, for pasting into an HTML email (e.g. in ASSD). |
| `jh-eisenach-logo.png` | Hostel logo on a white rounded tile (shown at 172×127 px, stored at 2×). |
| `google-g.png` | Google "G" badge (shown at 30×30 px, stored at 3×). |

The images are served with GitHub Pages:

- https://sumrizeventure.github.io/jh-eisenach-signature/jh-eisenach-logo.png
- https://sumrizeventure.github.io/jh-eisenach-signature/google-g.png

**Keep this repository public and keep the file names.** Emails that have already
been sent load the images from these addresses. To swap an image, upload a
replacement with the same name and size.

## GoHighLevel (automatic emails)

GHL's workflow email editor rewrites normal card code (links turn blue and underlined, the
button disappears). `ghl-code.txt` is the card as images with links, which GHL keeps:
open the workflow's Send Email action, switch the editor to source code, and paste the
content of `ghl-code.txt` where the card should appear.

| File | Purpose |
| --- | --- |
| `ghl-code.txt` | Paste-ready code for GHL: card image (links to the review page) + feedback line image (opens the email). |
| `jh-eisenach-card-image.png` | The card as one image (340 px wide, stored at 3×). |
| `jh-eisenach-feedback-image.png` | The grey feedback line as an image. |

## Premium variant

`jh-eisenach-premium-review-widget.html` is the same card in the premium style: the logo sits on a
black "card face" image (`jh-eisenach-card-face.png`, graphite with a soft shadow, no chip, so it
does not look like a payment card), the card has 18px corners and no divider. Install it like
the normal card. `ghl-code-premium.txt` is its image version for GoHighLevel
(`jh-eisenach-premium-card-image.png`, `jh-eisenach-premium-feedback-image.png`).
