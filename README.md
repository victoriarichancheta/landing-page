# Landing Page

My landing page for ITE 10 Practical Exercise 6 (CSS and Responsive Web Design),
based on the [Landing Page project](https://www.theodinproject.com/lessons/foundations-landing-page) from The Odin Project Foundations course.

Live site: https://victoriarichancheta.github.io/landing-page/

## What it uses

- One HTML file (`index.html`) and one stylesheet (`style.css`)
- **Flexbox** for the header, hero, information cards and call-to-action box
- **Media queries** at 900px (tablet: cards wrap into two rows) and 600px (phone: everything stacks in one column)
- Design colors and sizes from the Odin specs, with one accessibility change: the button blue was darkened from `#3882F6` to `#2563EB` to pass WCAG AA contrast
- Roboto from Google Fonts with `display=swap` and an Arial fallback

## Accessibility

- Skip link, `lang="en"`, labelled `nav`, landmarks (`header`, `main`, `footer`)
- Meaningful `alt` text on the hero image; decorative card icons use empty `alt`
- Visible focus outline for keyboard users, 44px-tall tap targets for nav links
- Checked with axe-core: 0 violations

## Credits

- Design: The Odin Project Foundations "Landing Page" project.
- Small icons in `images/` are simple SVG drawings I added for the cards.
- Roboto font loaded from Google Fonts (SIL Open Font License).
