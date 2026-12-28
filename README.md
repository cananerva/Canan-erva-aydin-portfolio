# Canan Erva Aydın | Personal Portfolio

Personal portfolio website of Canan Erva Aydın, a 4th-year Software Engineering student at İstanbul Sabahattin Zaim University working on computer vision, deep learning and autonomous systems.

**Live site:** [canan-erva-aydin-portfolio.netlify.app](https://canan-erva-aydin-portfolio.netlify.app)

The site is in Turkish.

## Contents

- **Projects:** research projects on autonomous UAVs for wildfire detection, four n8n automation projects, and course projects (age estimation from face images, certificate-based key distribution, a training management system, and an interactive balloon animation)
- **Experience:** T3 Foundation instructor mentor role, internships, and student club leadership
- **Awards:** Idea4travel first place and Neova Sigorta Ideathon finalist
- **Tools and languages:** technologies used in the projects, and language levels
- **Contact:** email, LinkedIn and GitHub

## Features

- **Detail pages:** Every project and experience title opens its own detail page. Each page has its own address (for example `#p-yas-tahmini`), so it can be shared directly. Pages close with the back button, the Escape key or the browser's back button, and the list returns to the same scroll position.
- **Design:** A dark hero with a metallic pink gradient name whose sheen follows the mouse, light sections for the content, and dark pink detail pages.
- **Bubbles:** Large bubbles rise once when the page first opens, and small bubbles appear wherever the visitor clicks or taps. Scrolling on a phone does not trigger them.
- **Responsive:** Works on desktop and phone; on small screens the menu opens as a side panel.
- **Email:** The email button tries to open the visitor's mail app and also copies the address, with a short notice. A separate button opens a new message in Gmail.
- **Accessibility:** Keyboard navigation with visible focus, and all animations are turned off for visitors who prefer reduced motion.

## Technologies

- HTML5, CSS3 and plain JavaScript, in a single `index.html` file with no frameworks or build step
- Google Fonts: Unbounded and Instrument Sans
- Netlify for hosting

## Project Structure

```text
├── index.html   # The whole site: content, styles and scripts
└── README.md    # Project documentation
```

## Deployment

The Netlify site is linked to this repository. Every change pushed to the `main` branch is published automatically within a minute or two. No build command or publish directory is needed.

## Running Locally

Open `index.html` in a browser. No installation is needed.

## Updating Content

- **Project, experience and award titles** are in the lists with the `index` class inside the `projeler`, `deneyim` and `dereceler` sections.
- **Detail pages** are the `<article class="page">` elements at the end of the file. Each title links to its page by id (for example `href="#p-balon"` opens `<article id="p-balon">`).
- To add a new item, copy an existing list item and its detail page, then give both a new, matching id.
