# FileMitra v1

A browser-first file utility website. This first release supports:
- Image compression (JPG, PNG, WebP input; JPG/PNG/WebP output)
- Image format conversion
- Image resizing
- PDF merge
- PDF page extraction

Video, audio and document conversion are shown as planned features and are not yet implemented.

## Run locally
Open `index.html` in a modern browser. The PDF tools load PDF-Lib from a CDN and therefore require an internet connection. Image tools use the browser Canvas API.

## Deploy free with GitHub Pages
1. Create a public GitHub repository, for example `filemitra`.
2. Upload `index.html` to the repository root (not inside a second `public` folder).
3. Open Settings -> Pages.
4. Under Build and deployment, choose Deploy from a branch.
5. Select `main` and `/ (root)`, then Save.
6. Wait for the Pages URL to appear.

## Privacy and limitations
Files are processed in the browser and are not sent to a FileMitra backend by this version. The PDF library is loaded from unpkg CDN. Browser image conversion can have format-specific limitations. This version has no accounts, server-side processing, analytics, ads or payments.

## Next development milestones
1. Add robust error handling, batch ZIP downloads and PDF compression.
2. Add browser-side document tools where practical.
3. Evaluate video/audio processing and device performance.
4. Add privacy policy, terms, abuse controls and security review before public monetization.
5. Validate the brand name and domain before purchasing a domain or filing a trademark.
