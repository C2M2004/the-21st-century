# The 21st Century — Digital Museum

Open `index.html` in Chrome, Edge, Firefox, or Safari. No build step or account is required.

## Features
- Responsive homepage, six galleries, 13 curated exhibits, and chronological timeline.
- Search across titles, tags, descriptions, category and year; filter by category or era; sort by date or title.
- Exhibit details, original vector illustrations, external reference links and two optional YouTube embeds.
- Browser-local bookmarks, nostalgia ratings, and submission review queue with JSON export.
- Date-aware archive spotlight, with a fallback when the collection has no anniversary today.

## Hosting
Upload `index.html` to any static hosting provider (such as GitHub Pages, Netlify, or Vercel). It is a single-file static site using hash-based routes. HTTPS hosting is recommended. Google Fonts and linked media require internet access; the core website works offline with fallback fonts. Video embedding is subject to YouTube availability and browser restrictions.

## Limitations and next steps
This is a working frontend, not a shared multiuser service. No authentication, server database, public submission moderation, or cross-device synchronization is configured. localStorage stores data on the current browser; clearing site data removes it. Some browsers restrict localStorage for file URLs. The current visual identity is a new interpretation of the original INST406 concept, not a direct Figma export. All illustrations are original editorial representations, not archival originals; original sources are linked. For production, add a curated, rights-cleared media library and a backend such as Supabase with authenticated moderation, validation, and row-level security.
