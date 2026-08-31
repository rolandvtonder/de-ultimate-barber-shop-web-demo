# De Ultimate Barber Shop — Website

A single-page website for De Ultimate Barber Shop, Newtown, Johannesburg.

## Files

| File | What it is |
|---|---|
| `index.html` | **The whole website.** All the HTML, styling and code is in this one file. |
| `assets/` | The photos and logo the site uses (optimised versions of `media/`). |
| `media/` | Your original screenshots and logo. Not used by the site — kept as backup. |
| `server.js` | A small preview server so you can view the site on your own PC. |

## Previewing it on your PC

Double-clicking `index.html` mostly works, but browsers block some things on
`file://` URLs. To see it exactly as visitors will:

```bash
node server.js
```

Then open **http://localhost:4321** in your browser. Press `Ctrl+C` in the
terminal to stop it.

## Putting it online

The site is plain static files, so it works on any host. The easiest free options:

- **Netlify Drop** — go to https://app.netlify.com/drop and drag this whole
  folder onto the page. You get a live URL in seconds.
- **Cloudflare Pages** or **GitHub Pages** — both work the same way.

Once it is live, add the URL to your Google Business Profile so the "Website"
button on your Google listing points to it.

## Making common changes

Open `index.html` in any text editor and use Find (Ctrl+F).

**Phone / WhatsApp number** — search for `27788880993`. It appears in several
places (the WhatsApp buttons, the floating button, the call links). The WhatsApp
links use the international format: `27` + your number without the leading `0`.

**Opening hours** — search for `Opening hours`. Update the table there, and also
the `8AM – 7PM · MON–SAT` badge and the hours in the footer.

**Address** — search for `Newgate` to find every place it appears.

**Social links** — search for `instagram.com`, `tiktok.com` or `facebook.com`.
Each appears in three places: the mobile menu, under the gallery, and in the
footer. There is also a `sameAs` list near the top of the file that tells Google
these accounts belong to your business — update that too if a link changes.

**Adding a new haircut photo:**
1. Put the image in `assets/` (name it something like `cut-10.jpg`).
2. Search for `cut-09.jpg` in `index.html`, copy that whole `<button>...</button>`
   block, paste it directly underneath.
3. In the copy, change the filename, the `alt` text (describe the cut — this
   matters for Google and for screen readers) and the caption.

Keep photos under about 200KB so the site stays fast on mobile data.

## Notes on what is in the site

- The nine reviews are the real Google reviews from your listing, quoted as-is.
- The rating badge says **5.0 / 43 reviews**. Update the numbers (search for
  `43 reviews`) as your review count grows.
- There is no price list — add one later if you want.
- Instagram, TikTok and Facebook are linked in the mobile menu, under the
  gallery, and in the footer. They are plain links, not live feeds — new posts
  will not appear on the site automatically.
- Booking is WhatsApp and walk-in only. There is no booking form, so nothing
  needs a server or database.
