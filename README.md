# Aurora Belle Template

A single-page, fairy-tale inspired portfolio template with a rich hero, curated project gallery, services, testimonials, and a contact form. Designed as a self-contained HTML file with embedded CSS and JavaScript.

## Highlights

- Elegant typography pairing (Cormorant Garamond, Cinzel, Nunito) loaded via Google Fonts
- Hero with animated portrait blob, orbiting elements, and custom cursor
- Floating sparkle particles and scroll-reveal animations
- Sections for About, Work, Services, Testimonials, and Contact
- Responsive layout adjustments for tablets and mobile
- Lightweight: no build tools or dependencies

## Quick Start

1. Open `index.html` in your browser.
2. Customize the content directly in the HTML.

## Customize

### Branding

- Update the site name in the nav and footer.
- Adjust the palette in the `:root` CSS variables.
- Swap the hero title, subtitle, and description copy.

### Content

- About stats, skill tags, and story text are in the About section.
- Project cards are in the Work section; update titles, tags, and descriptions.
- Services are listed in the Services section with icons and copy.
- Testimonials are in the Testimonials section.
- The Contact form fields and labels live in the Contact section.

### Motion and Effects

- Sparkles are generated in `createSparkle()`.
- Scroll reveal is controlled by the `IntersectionObserver` at the bottom of the file.
- The custom cursor is controlled by the `mousemove` listener and `animateRing()`.

## File Structure

- `index.html` - Full template (HTML, CSS, JS)

## Notes

- The contact form is a front-end demo only; it does not submit data to a server.
- Replace external links (socials and project links) with your own URLs.
- Google Fonts requires an internet connection; host fonts locally if needed.

## License

Use and modify this template for your own projects.