# Manual Test Plan

Run these tests in the same modern browser/device.

| Test | Steps | Expected result | Result |
|---|---|---|---|
| Valid upload | Enter name, choose JPG under 5 MB, tick consent, upload | Success message; photo appears in slideshow | Not run |
| Missing name | Leave name blank and submit | Browser requires name | Not run |
| Missing consent | Leave consent unticked and submit | Browser blocks submission | Not run |
| Unsupported file | Select a non-image file | File rejected with message | Not run |
| Oversized image | Select image over 5 MB | File rejected with message | Not run |
| More than 10 files | Select 11 images | Upload rejected | Not run |
| Returning visitor | Upload with a name, then upload again with same name | Same local visitor ID; old and new photos remain | Not run |
| Slideshow | Add at least two images and press Play | Advances every five seconds | Not run |
| Navigation | Press Previous and Next | Correct photo is displayed | Not run |
| Clear | Press Clear all photos and confirm | Browser-local photos are removed | Not run |

Record actual results and device/browser details before submission.
