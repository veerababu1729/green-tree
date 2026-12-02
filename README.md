# The Green Trees Initiative

A responsive, mobile-first nonprofit website for The Green Trees Initiative, focused on slowing climate change and creating sustainable opportunities for women in developing nations.

## Pages

- `index.html` - Home page
- `about.html` About Us page
- `donation.html` - Donation page

## Tech Stack

- HTML5 and CSS3 (plus lightweight vanilla JavaScript in `about.html` for the timeline carousel)
- Flexbox and CSS Grid for page layouts
- Mobile-first responsive design (`< 768px` mobile → `768px` tablet → `1080px` desktop)
- Custom display font: `FloodStd` (`assets/font/FloodStd.otf` via `@font-face`), Helvetica / Arial for body text

## Project Structure

```
green-tree/
├── index.html
├── about.html
├── donation.html
├── css/
│   ├── styles.css     (shared base reset, @font-face, header, newsletter .newsletter-section, footer .site-footer)
│   ├── home.css       (layout and responsive rules for home page)
│   ├── about.css      (layout and responsive rules for about us page)
│   └── donation.css   (layout and responsive rules for donation page)
├── assets/
│   ├── home/          (images and icons used on home page)
│   ├── about-us/      (images and icons used on about us page)
│   ├── donation/      (background image used on donation page)
│   └── font/          (FloodStd.otf display font)
├── README.md
└── .gitignore
```

## CSS Guidelines Followed

- Mobile-first workflow: base mobile styles, then `@media (min-width: 768px)` (tablet), then `@media (min-width: 1080px)` (desktop)
- Shared styles (`styles.css`) separated from per-page structural styles (`home.css`, `about.css`, `donation.css`)
- Flexbox and CSS Grid used throughout; `position: absolute` kept only for overlapping elements
- Responsive typography using `rem` (with `clamp()` scaling on the newsletter section)
- Percentages, flex, and grid tracks used instead of fixed container widths or heights
- Cross-page and in-page section navigation links connecting Home, About Us, and Donate

## Hosted

[View live on Netlify](https://green-tree-bq0j.netlify.app/)

## Design Reference

[Adobe XD Wireframes](https://xd.adobe.com/spec/a75faa97-2d9f-401c-6140-8fac4a6601aa-d16e/grid/)
