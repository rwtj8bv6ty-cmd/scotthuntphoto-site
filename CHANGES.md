# Site change log

A plain-language record of design changes to the site. Every change is also kept, with full detail, in the site's GitHub history.

## 19 December 2026: Mac app keeps photos as exported; panoramas up to 4500px

Requested by Scott.

- **Before:** the Mac app resized every uploaded photo to 2500px on the long edge and re-saved it as a new JPEG. That removed the colour profile, softened the image and undid the output sharpening from Photoshop, so a 3000px panorama went up at 2500px.
- **After:** a JPEG up to 4500px on the long edge (and under 6 MB) is uploaded exactly as exported. Only its camera metadata (EXIF/XMP, including GPS location) is removed. Larger photos, phone photos that need rotating, and other formats (HEIC, PNG, TIFF) are resized to 4500px, at slightly higher quality than before.
- **Why 4500px:** a panorama can fill about 2250 points across a large Retina screen such as a Studio Display, which is about 4500 actual pixels.
- **Not changed:** photos already on the site. The Space Between photos were resized to 2400px when the gallery was first built (13 Oct 2026), and photos uploaded since then were resized to 2500px; re-upload any you want at full size.
- **Files changed:**
  - `mac-app/web/app.js` (Mac app branch): new `webReadyJpeg` step before resizing; resize limit `MAX_PHOTO_EDGE` raised from 2500 to 4500.
  - `mac-app/README.md` (Mac app branch) and `README.md`: photo size guidance.
- **To use it:** download and install the new Mac app (see `mac-app/README.md`).
- **To undo:** revert this change in GitHub.

## 7 December 2026: Full CV and Full Artist Statement links underlined

Requested by Scott.

- **Before:** the small-capitals links (FULL CV, FULL ARTIST STATEMENT and the "← Back" links at the end of the CV and the artist statement) had no underline.
- **After:** they have a thin 1 px underline set a little below the letters, so they read clearly as links. Hover still brightens them to the accent color.
- **Files changed:** `src/style.css` (the same rule as the 7 December Full CV link style).
- **To undo:** change `text-decoration: underline` back to `text-decoration: none` in that rule, or revert this change in GitHub.

## 7 December 2026: About page, new shorter bio; Full CV link styled like Full Artist Statement

Requested by Scott.

- **Before:** the About page was a long bio listing awards, exhibitions and clients with dates, ending in a plain "Full CV" link.
- **After:** a shorter professional bio in four paragraphs (written with Scott). The detailed record now lives on the Curriculum Vitae page. The "Full CV" link at the bottom is set in the same small capitals, size, color and letter spacing as the "Full Artist Statement" link on The Space Between page, and brightens to the accent color on hover. The "← Back to About" link at the end of the CV page picks up the same style.
- **Files changed:**
  - `content/pages/about.json`: new bio text.
  - `src/style.css`: the Full Artist Statement link rule now also covers a lone link closing a text page (`.prose > div > p:last-child > a:only-child`).
- **Note:** on any text page, a final paragraph that is only a link gets this style.
- **To undo:** revert this change in GitHub.

## 7 December 2026: Instagram icon in the photography menu

Requested by Scott.

- **Before:** the Contact page had a text line, "Instagram: @scotthuntphoto".
- **After:** that line is gone. An Instagram icon now sits in the Scott Hunt Photography menu, directly under Contact, linking to instagram.com/scotthuntphoto (opens in a new tab). On phones it also appears in the menu under the home-page slideshow, between Contact and Rock'n H. It is the same icon the Rock'n H menu uses.
- **How to edit:** Site settings → *Scott Hunt Photography Instagram*. Change the handle there; clear it to hide the icon.
- **Files changed:**
  - `.pages.yml`: new Site setting `photoInstagram`.
  - `content/site.json`: `photoInstagram` set to `@scotthuntphoto`.
  - `content/pages/contact.json`: the old text line removed.
  - `build.mjs`: new `photoIg` helper; the icon is added after the menu pages in the sidebar and in the phone home menu.
  - `src/style.css`: `.photo-ig` styles (18 px icon on computers, 24 px on phones).
- **To undo:** revert this change in GitHub.

## 7 December 2026: Curriculum Vitae page, Full CV link on About, Instagram on Contact

Requested by Scott.

- **New page:** Curriculum Vitae, at `/cv/` (Pages → Curriculum Vitae in the editor). It is not in the menu; it is reached from the About page, the same way the full artist statement is reached from The Space Between. It ends with a "← Back to About" link.
- **About:** a "Full CV" link was added at the bottom of the page.
- **Contact:** an Instagram line, "Instagram: @scotthuntphoto", linking to instagram.com/scotthuntphoto, was added under the opening sentence.
- **Files changed:**
  - `content/pages/curriculum-vitae.json`: new page.
  - `content/pages/about.json`, `content/pages/contact.json`: the links above.
  - `src/style.css`: smaller section headings (h3) and slightly tighter bulleted lists on text pages, for the CV. No other page used h3 headings.
- **To undo:** revert this change in GitHub, or delete the page and links in the editor.

## 5 December 2026: coin intro, names fade in as the coins settle

Requested by Scott.

- **Before:** after both coins came to rest, the intro held still for about 0.8 seconds. Then the coins became buttons and the names under them ("Scott Hunt Photography" and "Rock'n H") started a 1.2-second fade. The names weren't fully visible until about 2 seconds after the coins stopped.
- **After:** the names start the same 1.2-second fade about 1 second before the coins stop rocking, so they finish just as the coins come to rest. The coins become buttons 0.1 seconds after they stop, at the same moment the names finish appearing.
- **Files changed:**
  - `src/intro/intro.js`: the hold after the coins stop went from 0.8 s to 0.1 s (`END` in `makeTimeline`). New settings `onSettling` and `settleLead` (1.0 s) let the page start the names a set time before the coins stop.
  - `build.mjs`: on the entrance page, the names start fading in at `onSettling`, 1 second before the coins stop. The fade is still 1.2 s.
- **To adjust:** change `settleLead: 1.0` in `build.mjs` (the entrance page section) to start the names earlier or later.
- **To undo:** revert this change in GitHub.
