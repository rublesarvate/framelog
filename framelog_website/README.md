# FRAMELOG by Shailesh Sarvate — local website prototype

## Run it
1. Extract the ZIP.
2. Open `index.html` in a modern browser, or serve the folder with a local static server.
3. Use **Admin / Upload** to add photographs and their metadata.

## Included
- Responsive editorial photography homepage.
- Masonry-style explore gallery, search, category filters and sorting.
- Photograph detail modal with photographer, capture date and capture time shown separately.
- Text-only collection cards, chronological archive and About section.
- One sample/reference photograph only; replace it with your own work.
- Local upload manager with publish/draft toggle and delete.
- Uploads persist in the current browser using localStorage.

## Important prototype limitations
This is a functional front-end prototype, not a public multi-user production service.
- Uploads are stored only in the browser where they were added.
- There is no real admin authentication or cloud database.
- Sample gallery images load from Unsplash and require an internet connection.
- EXIF extraction, Supabase storage, database policies, photographer profile routes and production SEO infrastructure are not connected yet.

Before public deployment, connect Supabase Auth, PostgreSQL, Storage and Row Level Security; implement server-enforced admin permissions; add EXIF parsing and image optimisation; and test the deployed site.


## Visual theme update
The interface uses a deep blue/teal foundation with pastel cyan accents, subtle blue gradients, and softer cool-toned panels instead of the original charcoal-and-gold palette.
