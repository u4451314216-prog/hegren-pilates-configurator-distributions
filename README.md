# Hegren Pilates — Product Configurator Packages

Welcome! This page is a plain, step-by-step guide to the **Hegren product
configurator packages**: what they are, how to download them, and how to put
them to use. Everything below, from downloading to previewing, is done with
ordinary browser clicks.

## What is this?

Each package is a **self-contained "mini-website"** for one Hegren product
configurator: download a ZIP file, unzip it, and you have the configurator
ready in front of you — nothing to install, no setup wizard, and no admin
rights required. Any modern browser is all you need to run one. The packages
are made for **authorized Hegren distributors**.

The idea is simple: you download the package and put its folder on
**your own website's hosting** — from then on, your website offers the
configurator to your visitors, running entirely from your side.

Note: this repository stores no program code — the only file in it is this
README. Every usable package hangs on a release, as shown below.

## What packages are available?

Right now, exactly one:

| Product | Package file | Download size | Size after unzipping |
|---|---|---|---|
| Talma 62 Reformer | `talma62-product-config-distributors.zip` | ~1.2 GB | ~1.2 GB more |

More products will follow: each new product gets its own similarly named
package, published on the Releases page when it is ready.

## How to download a package

One heads-up first: the package is large (about **1.2 GB**), so the download
simply takes a while on a slower connection.

**Route A — the one-click "latest" link (recommended):**

1. Click
   **[talma62-product-config-distributors.zip](https://github.com/u4451314216-prog/hegren-pilates-configurator-distributions/releases/latest/download/talma62-product-config-distributors.zip)** —
   this address always gives you the newest version.
2. When the browser asks, save the file. It normally lands in your
   **Downloads** folder.

**Route B — through the Releases page:**

1. Open the
   **[Releases page](https://github.com/u4451314216-prog/hegren-pilates-configurator-distributions/releases)**.
2. Click on the version you want. Today there are:
   - **v1.1.0** — published 2026-12-12 (the newest);
   - **v1.0.0** — published 2026-12-11.
3. Under **Assets**, download **talma62-product-config-distributors.zip** —
   that is the actual package. The other two files are optional helpers for
   cautious or technical users:
   - **talma62-product-config-distributors.zip.sha256** — a tiny "fingerprint"
     of the package, for confirming an intact download;
   - **SHA256SUMS.txt** — a plain list of those fingerprints.

   For a normal installation you can ignore both of them.
4. And again: the file lands in your **Downloads** folder.

Tip: the Releases page also shows each file's **exact size** — handy for
confirming that a big download like this completed.

## What to do with the ZIP file

1. **Unzip it.** On Windows: right-click the ZIP file and choose
   **Extract All…**. On a Mac: double-click the ZIP file. Either way you end
   up with an ordinary folder.
2. **Have a look inside.** You will find a small website:
   - **index.html** — the starting page (the "front door");
   - **assets/** — the app's code files and styles;
   - **reformer/talma62/** — the product images;
   - **icons/** — the little icons the app uses;
   - **version.json** — a stamp of this build: the date it was made and the
     package kind;
   - **LICENSE.txt** — the license terms;
   - **UPDATE.md** — the hosting recipe (see step 3 below);
   - **THIRD-PARTY-NOTICES.txt** — acknowledgements of other software used;
   - **bundle-manifest.json**, **SHA256SUMS.txt**, **robots.txt** —
     housekeeping files; you can ignore them.

   In total the folder holds **2,286 files** — one complete, self-sufficient
   website. Nothing to install and no database — and while the fancy letter
   styles come from Google's public fonts service when you are online, the
   configurator itself runs fine offline too (the letter shapes just look
   plainer).
3. **Put it on your website — the real purpose.** The folder you unzipped
   IS the whole website: get it onto your own hosting (your server, your
   control panel's file manager, your provider's hosting page — the
   step-by-step recipe = the **UPDATE.md** file inside the folder; an IT
   person can follow it in minutes). From then on your site serves the
   configurator: your visitors choose the Talma 62's options, and the page
   produces a printable spec sheet with a product code they can keep —
   no special software needed.
   *Just want a quick look first?* Try opening **index.html** by
   double-clicking it. If your browser shows a blank page or refuses,
   that is the *browser* being strict about files opened straight from
   the disk — once it is hosted per the recipe above, it loads normally.
4. **Choose the language** by adding a small tag to the end of the web
   address of the page: `?lang=el` for Greek or `?lang=en` for English
   (those are the only two today).
5. **The legal papers live in the folder too:** the license terms are in
   **LICENSE.txt** and the third-party software notices are in
   **THIRD-PARTY-NOTICES.txt**.

## Requirements & compatibility

- A **modern web browser** — Chrome, Edge, Firefox or Safari (a recent
  version of any of them).
- About **1.2 GB** of free space for the download, plus roughly the same
  again for the unzipped folder — keeping **2.5–3 GB free** in total is
  comfortable.
- **No admin rights**, and nothing to install.
- Works on desktops and laptops. (Phones are not the target surface.)

## Versions & updates

| Version | Published |
|---|---|
| **v1.1.0** | 2026-12-12 (the newest) |
| **v1.0.0** | 2026-12-11 |

There is no fixed release schedule — a new version appears on the **Releases**
page whenever Hegren ships an improvement. Three things to remember:

- The **latest** download link always gives you the newest version — no
  searching needed.
- Inside the package, **version.json** shows the exact build date of that
  copy.
- Copies do **not** update themselves: when Hegren tells you a new version is
  out, download the newest ZIP again and replace your existing folder.

## Troubleshooting

1. **"404 / Not Found" when I click a download link.**
   Use the **Releases** page route (Route B above) — the "latest" link is the
   most robust. If even that fails, the exact file name may have changed; the
   Releases page always shows the current file names, and Hegren announces
   new versions to its distributors.
2. **The download stops, fails, or the file looks odd.**
   First, simply download the file again. A healthy package is about
   **1.2 GB** — the exact size is listed for each release on the Releases
   page. Still no luck? Try a different browser, and check that you have
   enough free disk space.
3. **The ZIP file will not open.**
   Almost always this means the download was incomplete. Download it again
   and make sure the file looks and feels large — close to **1.2 GB**. If the
   size is right and it still will not open, try a different unzip program or
   a different browser.
4. **"I opened index.html and the page is blank (or refuses to load)."**
   Head back to step 3 of "What to do with the ZIP file" above — that note
   explains why it happens and points to the reliable **UPDATE.md** hosting
   recipe.
5. **"The names, sizes or dates look different from what this README says."**
   The **Releases page** is always the current source of truth for file
   names, sizes and dates — trust it over these words.
6. **I still need help.**
   Write to Hegren at **info@hegren.gr**. Mention what you were doing, what
   you saw, and the version (and build date, from **version.json**) of your
   package.

## License & legal

The packages are licensed for **authorized Hegren distributors only**. The
full license terms are inside the package (**LICENSE.txt**), and the
acknowledgements of other software are in **THIRD-PARTY-NOTICES.txt**.
Framing, mirroring or white-labeling the configurator is not permitted, and
the simplest path to an answer for anything unclear is one e-mail to
**info@hegren.gr**.

(Prefer Hegren to run the hosting for you instead of self-hosting? Ask at
**info@hegren.gr** about the hosted option.)

## Quick reference card

| | |
|---|---|
| Package | **talma62-product-config-distributors.zip** (Talma 62 Reformer) |
| Latest download | https://github.com/u4451314216-prog/hegren-pilates-configurator-distributions/releases/latest/download/talma62-product-config-distributors.zip |
| Releases page | https://github.com/u4451314216-prog/hegren-pilates-configurator-distributions/releases |
| Questions & help | info@hegren.gr |
| Before going live | Read **UPDATE.md** inside the package first. |
