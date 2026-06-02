# Happy Valley Finance Conference — Website

A single-page website for the **Happy Valley Finance Conference**, hosted by the
Department of Finance at the Penn State Smeal College of Business.
**August 12–14, 2026 · State College, PA.**

The whole site is one self-contained file — `index.html` — with all styles embedded,
plus an `assets/` folder of photos. No build step, no dependencies.

## Editing the content

Open `index.html` in any text editor. It's plain HTML, organized by section with
clear comments (`<!-- ============ HERO ============ -->`, etc.):

- **Dates / location** — in the hero and the "At a glance" card near the top.
- **Organizing committee** — the "Hosts & organizers" section. Replace the
  `Add committee member names` placeholder with the real names/titles.
- **Program** — currently a "coming soon" placeholder; drop the schedule in when ready.
- **Contact email** — `psufinconf@psu.edu` (find & replace to change it everywhere).
- **Submissions status** — the "Call for papers" section is marked *Submissions closed*.

## Swapping in the official Smeal logo

In the footer there's a text placeholder lockup ("PennState Smeal College of Business").
Search `index.html` for `SWAP:` — a comment shows how to replace it with the official
mark:

    <img src="assets/smeal-logo.png" alt="Penn State Smeal College of Business" height="42">

Drop the approved logo file into `assets/` and swap that one line. Use the official
Smeal / Penn State asset per University brand guidelines.

## Preview locally

From this folder:

    python -m http.server 8744

then open <http://localhost:8744>. (Or simply double-click `index.html`.)

## Publish to GitHub Pages

1. Create a new repository on github.com — e.g. `happy-valley-finance-conference`.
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

## Photo credits

Photographs are from Wikimedia Commons, licensed CC BY-SA 4.0:

- Hero — Happy Valley ridge vista (Mount Nittany area) — **Famartin**
- Nittany Lion Shrine (divider band) — **Famartin**
- Campus walkway (Travel) — **Goonsnick**

Attribution is in the site footer. If you replace these with official Penn State
photography, you can remove that credits line.
