# FormaCrest
Reusable Next.js App Router cinematic interior concept website. Node 20+.

## Run
`npm install` then `npm run dev`; open http://localhost:3000. Production: `npm run build` and `npm start`. Deploy using a Next.js-compatible host (e.g. Vercel or Netlify). No API keys needed for the demo.

## Customize
Edit `app/data.js` for branding, contact recipient, scene copy, material categories and normalized final-frame hotspot positions. Edit `app/style.css` for visual identity and `app/layout.js` for metadata. Demo is noindex intentionally; change robots after client approval. All portfolio imagery is AI concept material; replace with verified client projects before launch. No fabricated testimonials. The enquiry form is demo-only until an email is configured; configured mode opens the visitor's email client, not a server-side submission. Add a real form endpoint/CRM and spam protection before production.

## Media
18 selected videos from supplied archive, paired by orientation. First and last frame WebP posters extracted from actual videos. Original MP4s retained; audio muted in browser. Extra landscape study clip excluded in favor of alternate study clip. Final exterior clips are dusk/blue-hour rather than fully nighttime. Source assets are not guaranteed architecturally identical across orientations. Portrait selection uses viewport aspect ratio <= 4:5. Native scroll seeking with lazy video mounting, reverse scroll, reduced-motion stills and accessible feature buttons. Hotspot positions are initial estimates; calibrate on actual end frames and devices. For smoother seeking, optionally re-encode each MP4 with ffmpeg `-an -c:v libx264 -crf 23 -g 12 -sc_threshold 0 -movflags +faststart` and test on target devices. Browser and production build testing required before launch.
