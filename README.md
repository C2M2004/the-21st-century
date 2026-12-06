# The 21st Century — Digital Museum (photo edition)

All 33 exhibits now use the project-supplied images, saved in `images/` as WebP files. The existing nine galleries, exhibit text, historical references, timeline, navigation, filters, bookmarks, ratings and submission functionality remain unchanged.

## Deploy to GitHub Pages
Extract this ZIP. Upload `index.html`, `README.md` and the entire `images/` folder to the root of your existing repository (main branch). Replace the old HTML and README. Keep the folder name and filenames intact. No build step is required.

## Local preview
Open `index.html` after extraction. Keep the `images` folder beside it. Images are local; fonts, external references and embedded video still need internet access.

## Image notes and permissions
The images were supplied by the project team. Their original authors, licenses and permission for public republication have not been independently verified. Historical references in the museum are not automatically image-source or license citations. Confirm image rights or use appropriately licensed alternatives before public deployment. The recession photograph depicts a 2011 protest in the aftermath of the crisis; the Animal Crossing image is later Switch 2 Edition artwork. These distinctions are labeled in the exhibits.

## Editing
Edit `A` / `A.push(...)` in `index.html` for exhibit text, `CATS` for galleries, and `MEDIA` for image paths and captions. Bookmarks, ratings and submissions are stored in each visitor's browser; no shared database is configured.
