# Happy Valley Finance Conference: Website

A single-page website for the **Happy Valley Finance Conference**, hosted by the
Department of Finance at the Penn State Smeal College of Business.
**August 12–14, 2026 · State College, PA.**

The whole site is one self-contained file, `index.html`, with all styles embedded,
plus an `assets/` folder of images. No build step, no dependencies.

## Editing the content

Open `index.html` in any text editor. It's plain HTML, organized by section with
clear comments (`<!-- ============ HERO ============ -->`, etc.):

- **Dates / location:** in the hero and the "At a glance" card near the top.
- **Host:** the "Hosted by Penn State Smeal" section, which links to the Department
  of Finance and the Smeal College.
- **Program:** currently a "coming soon" placeholder; drop the schedule in when ready.
- **Contact email:** `psufinconf@psu.edu` (find & replace to change it everywhere).
- **Submissions status:** the "Call for papers" section is marked *Submissions closed*.

## Logos

The official Smeal lockup is already in place in the header and footer, using the
reversed (white) version for the navy background:

- `assets/smeal-logo.png`: reversed/white lockup (used on dark backgrounds)
- `assets/smeal-logo-color.png`: full-color lockup (for light backgrounds)

These came from the Smeal logo resources. Use official Penn State / Smeal marks per
University brand guidelines.

## The Venue & Travel image

The "Venue & Travel" section shows a public-domain vintage Old Main postcard
(`assets/old-main-postcard.jpg`, Boston Public Library, no known copyright
restrictions). To swap in a different image (e.g. a Lake Perez or campus photo you have
the rights to), drop it into `assets/` and update the `<figure class="postcard">` block
in the Travel section of `index.html`. A licensed campus-walkway photo
(`assets/penn-state-campus.jpg`) remains in `assets/` as an alternative.

## Preview locally

From this folder:

    python -m http.server 8744

then open <http://localhost:8744>. (Or simply double-click `index.html`.)

## Publish to GitHub Pages

1. Create a new repository on github.com, e.g. `happy-valley-finance-conference`.
2. Push this folder to it:

       git remote add origin https://github.com/<you>/happy-valley-finance-conference.git
       git branch -M main
       git push -u origin main

3. In the repo: **Settings → Pages → Source: Deploy from a branch**, branch `main`,
   folder `/ (root)`, Save.
4. The site goes live at `https://<you>.github.io/happy-valley-finance-conference/`
   within a minute or two.

For a custom domain (e.g. `happyvalleyfinanceconference.com`): add it under
Settings → Pages → Custom domain, and commit a `CNAME` file containing the domain.

## Image credits

Bundled images:

- Hero, Happy Valley sunrise vista: licensed via **Shutterstock** (image ID 205187788; standard license)
- The Corner / downtown State College (divider band): licensed via **Shutterstock** (image ID 2660766931; standard license)
- Nittany Lion Shrine (photo band): licensed via **Shutterstock** (image ID 2442907513; standard license)
- Old Main vintage postcard (Venue & Travel): Tichnor Brothers Collection, **Boston Public Library** (no known copyright restrictions)
- Penn's Cave (Venue & Travel): **Ruhrfisch**, CC BY-SA 3.0 (Wikimedia Commons)
- Campus walkway (optional fallback, not currently shown): **Goonsnick**, CC BY-SA 4.0 (Wikimedia Commons)

Displayed-image attribution is in the site footer. The Smeal logos are Penn State /
Smeal trademarks, used here for the department's own conference.
