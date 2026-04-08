# Siemens Asset Demo

HTML template page for the Siemens tablet demo with Napster AI Companion.

## Quick Start

Open `index.html` in a browser. No server or build step required.

## File Structure

```
index.html       - Main demo page
styles.css       - All styles (edit CSS variables at the top to tune colors/spacing)
assets/          - Placeholder images (replace with real assets, keep filenames or update src in HTML)
```

## How to Customize

### Swap media content
Replace the `src` attributes on `<img>` tags in `index.html`, or overwrite the placeholder files in `assets/` with your own images using the same filenames.

To use video instead of an image:
```html
<!-- Replace this -->
<img src="assets/your-image.jpg" alt="Description">

<!-- With this -->
<video src="assets/your-video.mp4" autoplay muted loop></video>
```

### Embed the AI Companion
Place the Napster agent embed code inside the `<div class="ai-companion__embed">` container. Adjust `--ai-companion-height` in `styles.css` if the agent needs more or less vertical space.

### Change colors or spacing
Edit the CSS custom properties at the top of `styles.css` under `:root`.

### Update the QR code or branding
Replace `assets/placeholder-qr.svg` and `assets/napster-logo.svg` with final assets.
