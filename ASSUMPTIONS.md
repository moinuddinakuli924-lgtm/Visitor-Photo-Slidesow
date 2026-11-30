# Assumptions

1. A visitor is identified by their entered name, normalized to lowercase and trimmed, on the same browser/device. This is a simple demonstration identity, not secure identity verification.
2. A generated visitor ID is stored in localStorage for each normalized name. Reusing the same name in that browser reuses the ID.
3. Photos are stored in the browser's IndexedDB and remain available on that device until browser data is cleared or the user clears the app photos.
4. The slideshow displays all photos stored in the current browser, not only the latest visitor's photos.
5. Each photo is displayed for five seconds. Previous/next controls are provided.
6. Only JPG, PNG, WEBP and GIF files are accepted; each file is limited to 5 MB and each upload to 10 files.
7. Consent is collected through a required checkbox before photos are saved.
8. Since no backend is included, simultaneous uploads from separate devices cannot be centrally coordinated. Uploads in one browser are processed sequentially.
9. The app is a prototype suitable for demonstration, not a production public-screen system. A production version needs server-side validation, centralized storage, access controls, moderation, retention/deletion policy and cross-device synchronization.
