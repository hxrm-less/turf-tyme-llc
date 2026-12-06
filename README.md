# TURF TYME LLC — preview website

A one-page website for **TURF TYME LLC** (Harrisonville, MO), built as a **preview**. It is not the
official site yet: the page shows a "Preview" ribbon and is hidden from Google.

Everything on the page comes from the business's public Google listing (name, phone,
city, rating, reviews, hours, photos). The service list is a draft for the owner to confirm.

Planned address: https://hxrm-less.github.io/turf-tyme-llc/

## How to launch

1. **Confirm the content.** Edit the service list in `index.html` so it matches what the
   business really offers, then delete the "Draft service list" note and the "Preview" ribbon
   (`<div class="ribbon">`) and the "Preview built by" footer line if wanted.
2. **Let Google index it.** In `index.html`, find the comment
   `<!-- LAUNCH: delete the next line to let Google index this site -->` and delete the
   `<meta name="robots" ...>` line right below it.
3. **Connect the contact form.** At the top of the script at the bottom of `index.html`:
   - Web3Forms (free): create an access key at web3forms.com using the owner's email, then set
     `FORM_ENDPOINT = "https://api.web3forms.com/submit"` and `FORM_ACCESS_KEY = "<the key>"`.
   - or Formspree: set `FORM_ENDPOINT = "https://formspree.io/f/<form id>"` and leave the key empty.
   Until `FORM_ENDPOINT` is set, the form sends and stores nothing.
4. **Custom domain (optional).** In the GitHub repo: Settings → Pages → Custom domain. Then update
   the `canonical`, `og:url`, `og:image` and JSON-LD `url` values in `index.html` to the new domain.

## Photo credits

- `work-1.webp`: photo from the business's public Google listing (uploader not recorded). Long mowed lawn with straight stripes leading toward a house and trees.
- `work-2.webp`: photo from the business's public Google listing (uploader not recorded). Mowed lawn with curving stripes beside a pond bank under a blue sky with clouds.
- `work-3.webp`: photo from the business's public Google listing (uploader not recorded). Mowed lot with stripes next to a gray block building, brick buildings in the background.
- `work-4.webp`: photo from the business's public Google listing (uploader not recorded). Wide field mowed in wavy stripes with trees on the horizon.
- `work-5.webp`: photo from the business's public Google listing (uploader not recorded). Lawn mowed in wavy stripes seen across a swimming pool, with solar panels in the distance.
- `work-6.webp`: photo from the business's public Google listing (uploader not recorded). Mowed grass with stripes alongside a gravel driveway and a wooden rail fence.

## Files

- `index.html`: the whole site (CSS and JS are inline; no external requests)
- ``: WebP photos
- `photos.json`: source file, width and quality for every image

Preview built by Ibrahim Ayyad · (816) 469-2662
