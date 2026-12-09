# Pete Thinkful — Artist Portfolio

## Project overview

This is a single-page portfolio for Pete Thinkful, an artist and art educator based in Denver, Colorado. The page introduces Pete, presents three works, and gives visitors a way to contact or follow him.

## Original and revised layout

### Original reference layout

The supplied reference presents a centered “Pete | Artist” heading and navigation, followed by an About section, a vertical portfolio gallery, and a Contact section. It uses a warm beige background, dark text, red links, and a circular portrait. The screenshot provided for reference is zoomed out, so its text and images appear smaller than they do at normal browser zoom.

### Revised layout

The implemented page keeps the reference’s single-column order and appearance, while using a readable 600px maximum content width, consistent section spacing, responsive side padding, and visible keyboard focus styles. The About section places Pete’s greeting above the circular portrait. The portfolio remains vertically stacked, and the Contact section and footer complete the page.

### Text mock-up

```text
Pete | Artist
About   Portfolio   Contact

About
Hi! I'm Pete
[Circular portrait]
Introduction, interests, contact link
Pete's Background and biography

Portfolio
Abstract Red       [Artwork]       Description
Spiral Zany        [Artwork]       Description
Melted Rainbow     [Artwork]       Description

Contact
Introduction and numbered social links
Footer
```

## Implementation plan

1. Build the semantic page structure in the assignment’s content order.
2. Add the supplied copy, portrait, and three local artwork images.
3. Connect navigation and contact links to page sections.
4. Apply the required colors, centered headings, centered images, and circular portrait border.
5. Check the page in the browser, then verify section links, image paths, and alternative text.

## Color and typography

The background uses the required warm beige (`#eae2b7`). Text and the portrait border use deep blue (`#003049`); links use red (`#d62828`) and turn orange (`#f77f00`) on hover. Serif headings provide contrast with the sans-serif body copy. The page uses a narrow reading column and adjusts its spacing on smaller screens.

## Key decisions and trade-offs

- The portfolio items are stacked vertically rather than arranged in a grid to follow the simple centered reference layout.
- Local images keep the portfolio independent of external image hosting.
- The supplied color values were used directly; no separate color-picker tool was used for this implementation.
- Google Fonts provide the serif and sans-serif styles, with system-font fallbacks if the font service is unavailable.
- The LinkedIn, Instagram, and Pinterest links are placeholders because real profile URLs were not supplied. Replace each `#` with the correct profile URL before publishing.

## AI disclosure

Replit Agent was the AI tool used for this project. It helped interpret the assignment, draft and revise the HTML and CSS, and write this README. This was useful for turning the written requirements into a working page and checking the implementation against the requested structure and styles. The assignment supplied the required text, images, and color values. No separate AI or color-picker tool was used. Add any other tools you personally used before submitting.

## Troubleshooting and learning reflection

During this implementation, `index.html` was empty in the workspace, while the expected portrait and artwork files were present in the `images` folder. The page structure was filled in and the local image paths were checked. The published HTML was submitted to the W3C Nu HTML Checker, which returned no errors or warnings. Section links and image alternative text were also checked.

Use your own experience to complete the reflection below. Do not present the implementation notes above as personal work or learning unless they match what you did.

- **Key decisions:** Which design or code decisions did you make, and why?
- **Challenge and debugging:** What issue did you encounter? What steps did you take to diagnose and fix it?
- **Learning moments:** Which HTML or CSS concepts did you understand better while working on the page?

## GitHub history and Replit screenshots

### Current Replit preview

This full-page screenshot shows the final layout, color palette, portrait treatment, portfolio gallery, contact links, and footer:

![Full-page screenshot of the portfolio in Replit preview](screenshots/final-portfolio.jpg)

### GitHub commit history

| Commit | Message |
| --- | --- |
| [`75da9b6`](https://github.com/uribeosc15/pete-protfolio/commit/75da9b6168518676ca0f955c2d67bcccd1f298e4) | Add Pete Thinkful portfolio site |
| [`81e3459`](https://github.com/uribeosc15/pete-protfolio/commit/81e345916f5734775f153e53040667b90b59232e) | Add files via upload |
| [`0fd9f82`](https://github.com/uribeosc15/pete-protfolio/commit/0fd9f82edb1d48496114299afb9f055ca765f894) | Update README.md |
| [`08233f5`](https://github.com/uribeosc15/pete-protfolio/commit/08233f591139ef9bb267cb494c2e30a6e42fd4f5) | Initial commit |

The first listed commit added the portfolio source files. The [complete GitHub history](https://github.com/uribeosc15/pete-protfolio/commits/main/) includes any later commits. Add any additional Replit screenshots that document your own decisions or work process; the screenshot above documents the final page only.
