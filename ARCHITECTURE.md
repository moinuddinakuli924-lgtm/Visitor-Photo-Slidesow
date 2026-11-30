# Architecture

## Stack and reasons
- HTML/CSS: simple responsive interface that works in a mobile browser.
- Vanilla JavaScript: no build tools or package installation required.
- IndexedDB: stores image blobs more reliably than localStorage.
- localStorage: remembers a generated visitor ID for each entered name.

## Data model
`Photo` record in IndexedDB:
- `id`: auto-increment primary key
- `name`: visitor display name
- `visitorId`: generated browser-local visitor identifier
- `blob`: uploaded image file
- `created`: timestamp

## Flow
```mermaid
flowchart TD
 A[Visitor opens app] --> B[Enter name and select photos]
 B --> C[Give display consent]
 C --> D{Validate type and size}
 D -->|Invalid| E[Show error]
 D -->|Valid| F[Create or reuse visitor ID]
 F --> G[Save image blobs to IndexedDB]
 G --> H[Refresh slideshow list]
 H --> I[Display photos for five seconds each]
```

## Important boundary
All storage is browser-local. A separate TV or another visitor's phone cannot see these images. Cross-device public display requires a backend and shared cloud storage, which are outside this prototype.
