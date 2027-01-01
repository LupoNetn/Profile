# Profile Card

A small static profile / social-links card for Lupo Oluwatobi. It is a
single HTML page with one stylesheet and a photo — an early exercise in
building a centred card layout with hoverable link buttons. It is not a
GitHub profile README and it is not connected to any backend.

![Profile photo used on the card](myimage.jpg)

## What it shows

- A circular profile photo (`myimage.jpg`).
- The name "Lupo Oluwatobi" and location "Lagos, Nigeria".
- A one-line bio: "Fullstack developer with a passion for providing
  solutions."
- Five stacked link buttons: GitHub, LinkedIn, Instagram, Twitter, and
  Frontend Mentor.
- A hover state that turns each button green with dark text.

## Layout

```mermaid
flowchart TD
    A["body<br/>black background"] --> B[".profile-div card<br/>dark grey, rounded, centred"]
    B --> C["Circular photo"]
    B --> D["Name + location + bio"]
    B --> E["Five .link-btn buttons"]
    E --> F["Hover: green background"]
    G["@media max-width: 767px<br/>wider card margins"] --> B
```

The card is centred with percentage margins on desktop; below 767px a media
query widens the card relative to the screen so it stays usable on phones.

## Tech stack

| Layer | Choice |
| --- | --- |
| Markup | Plain HTML |
| Styling | Hand-written CSS, one media query, hover states |
| Behaviour | None — no JavaScript |
| Build step | None |

## Project structure

```text
.
├── profile.html.html  # the page (note the double extension)
├── profile.css.css    # the stylesheet (also a double extension)
└── myimage.jpg        # profile photo
```

The double file extensions are how the files were originally saved; the
HTML links to `profile.css.css`, so the page works as-is.

## Run it locally

Open `profile.html.html` in a browser, or serve the folder and visit that
file:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000/profile.html.html
```

## Known limitations

- All five buttons link to `#` — they are placeholders and do not yet point
  at real profiles.
- The page `<title>` is empty and the photo has an empty `alt` attribute.
- The viewport meta tag is malformed (`device-width` instead of
  `width=device-width`), which can affect mobile scaling.

## What was practised

- Centring a card with margins and text alignment.
- Circular images with `border-radius: 50%`.
- Block-level buttons with a hover state.
- A first mobile media query.

Coded by Lupo Oluwatobi.
