# Siemens Asset Demo

HTML template page for the Siemens tablet demo with Napster AI Companion.

## Quick Start

Open `index.html` in a browser. No server or build step required.

## File Structure

```
index.html       - Main demo page (3 sections: companion, media, footer)
styles.css       - All styles (edit CSS variables at the top to tune colors/spacing)
assets/
  napster-qr.svg           - QR code linking to napster.com/enterprise
  napster-logo.svg         - Horizontal Napster logo (white)
  napster-logo-stack.svg   - Stacked Napster logo (white)
  napster-icon.svg         - Napster icon only (white)
  placeholder-main.svg     - Main media placeholder (replace with real content)
  placeholder-thumb-*.svg  - Thumbnail placeholders (replace with real content)
```

## How to Customize

### Embed the AI Companion
Place the Napster companion iframe inside the `<div class="ai-companion__embed">` container. Remove the dashed border styling once embedded. Adjust `--ai-companion-height` in `styles.css` if needed.

### Swap media content
Replace the `src` attributes on `<img>` tags in `index.html`, or overwrite the placeholder files in `assets/` with your own images.

To use video instead of an image:
```html
<video src="assets/your-video.mp4" autoplay muted loop></video>
```

### Change colors or spacing
Edit the CSS custom properties at the top of `styles.css` under `:root`.
