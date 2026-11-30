# Visitor Photo Slideshow

A mobile-friendly browser application for collecting visitor photos and showing them in a timed slideshow.

## Features
- Visitor enters a name and selects multiple photos.
- Consent is required before upload.
- Accepts JPG, PNG, WEBP and GIF; maximum 5 MB each and 10 per upload.
- Photos are shown in a slideshow, changing every 5 seconds.
- A returning visitor using the same name on the same browser/device receives the same locally stored visitor ID; previous photos remain in the slideshow.
- Uses IndexedDB for browser-side photo storage.

## Technology
HTML5, CSS3, vanilla JavaScript, IndexedDB and localStorage. No server or API keys are required.

## Run
Open `index.html` in a modern browser, or publish the repository with GitHub Pages (Settings → Pages → Deploy from a branch → main → /root).

## Important deployment and privacy limitation
This is a client-side demonstration. Photos and visitor IDs are stored only in the current browser on the current device. They are NOT synchronized between different phones or a separate TV/computer. For a real shared public display, add a secure backend/cloud database, authentication, moderation, deletion controls and a dedicated display client. Do not upload sensitive or private photographs.

## Testing
See `TEST_PLAN.md`. Test on the same browser/device used for the slideshow.
