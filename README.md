WIP

<!-- # Fettucine Fits ✦ Make Your Fire Fit

A digital closet for organizing clothes, building outfits, and saving the looks you love

**By Claire Lee**

## The problem

People struggle to decide what to wear, remember combinations that worked, keep track of what they own, and picture new outfits before getting dressed.

## What it does

- **Upload your clothes.** Add photos from your camera roll or drag them in. Photos are resized in the browser, and plain backgrounds (a wall, bed or floor) are removed automatically so pieces look like cut-outs.
- **Sort by type.** Hats, tops, bottoms, shoes, bags, accessories, and jewelry each get their own filter. The type is guessed from the file name.
- **Dress Me.** Flip through each slot with arrows, lock the pieces you love, and **Shuffle** the rest.
- **Try it on.** Add a face photo and see any outfit on a paper doll with your face. Hats go on your head, shades over your eyes, necklaces at your neck.
- **Save fire fits.** Name each look and load it back into the closet with **Wear again**.
- **Your own folders.** Create, rename, and delete folders (concerts, interviews, a trip) and move fits between them. Deleting a folder moves its fits to Unsorted, with undo. The demo closet keeps a fixed set: Everyday, Class, Work, Date night, Party, and Travel.
- **AI stylist.** Get a fit name, a fire rating, a vibe check, three styling tips, and the one piece that would finish the look. When hosted as a Claude artifact, it calls Claude (and can see your photos). Anywhere else, it falls back to a built-in rule-based stylist, so the button always works.
- **Accounts.** Sign up or log in, or try the demo closet in one click.

## Tech

| Version | Frontend | Backend | Data |
| --- | --- | --- | --- |
| v1 (HSO Analyst Masterclass) | HTML, CSS, JavaScript | PHP | MySQL via XAMPP / phpMyAdmin |
| v2 (this repo) | Single-file HTML, CSS, vanilla JavaScript | none | `localStorage` in the browser |

v2 is a static rebuild focused on interaction design: a hash router for the views, an SVG illustration system for the starter pieces, canvas-based image resizing and flood-fill background removal, and a graceful fallback when AI isn't available. It has no build step and no dependencies apart from Google Fonts.

The v1 data model it mirrors: `USERS` upload many `OUTFITS` (closet items). Items are associated many-to-many with `FIREFIT_ITEMS`, which build `FIREFITS` (saved outfits).

## Run it locally

No install needed. Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```

## Deploy with GitHub Pages

1. Push this folder to a GitHub repository.
2. In the repo, go to **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, pick `main` and `/ (root)`, then **Save**.
4. Your site goes live at `https://<your-username>.github.io/<repo-name>/` and updates a minute or so after every push.

## Privacy

Accounts, closets, face photos and saved outfits are stored only in the visitor's own browser. Nothing is uploaded to a server. Passwords are hashed with SHA-256 before they are stored, but because everything lives in the browser, the accounts are for separating closets, not for real security.

## Roadmap

- Real backend (for example, Supabase or Firebase) so closets sync across devices
- Add Friends: share fits and browse friends' closets
- Photorealistic virtual try-on through an image-generation service
- Outfit calendar for planning looks around events
