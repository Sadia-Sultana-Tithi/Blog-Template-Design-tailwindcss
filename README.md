# TrendTalk: Blog Template with Tailwind CSS

A clean, responsive blog front end built with **HTML and Tailwind CSS**. It has two pages: a home page with sidebars, and an article page.

![Home page](img/index.png)

## Pages

| Page | Contents |
|---|---|
| [`src/index.html`](src/index.html) | navigation with search box, category list with post counts, random posts, a featured article, a grid of recent posts, social links, popular posts and a tag cloud |
| [`src/view.html`](src/view.html) | single-article layout with header image, body text and sidebar |

![Article page](img/view.png)

## Features

- **Responsive layout**: three columns on large screens. On phones and tablets the content stacks, with the article first and the sidebars after it, and the navigation condenses (search box and labels hidden).
- Card-based design with hover states, rounded corners and subtle shadows
- Typography with *Poppins* and *Roboto* (Google Fonts) plus a serif for headlines
- Icons from Font Awesome
- Optimised images: photos resized to at most 1600 px and saved as progressive JPEGs (2.6 MB in total instead of 24 MB)
- Relative asset paths, so the pages work when opened locally and on GitHub Pages

<p align="center"><img src="screenshots/home-mobile.jpg" width="260" alt="Mobile view"></p>

## Getting started

```bash
git clone https://github.com/Sadia-Sultana-Tithi/Blog-Template-Design-tailwindcss.git
cd Blog-Template-Design-tailwindcss
npm install          # installs the Tailwind CSS CLI
npm run dev          # rebuilds src/output.css whenever the HTML changes
```

Then open `src/index.html` in your browser. The compiled `src/output.css` is committed, so you can also open the pages without installing anything.

## Project structure

```
src/index.html      home page
src/view.html       article page
src/input.css       Tailwind entry file (@tailwind base/components/utilities)
src/output.css      compiled CSS used by the pages
tailwind.config.js  content paths and custom font families
img/                images and screenshots
```

## Customising

- Colours, spacing and typography: edit the utility classes in the HTML, or extend the theme in `tailwind.config.js`
- Fonts: change the Google Fonts link in the `<head>` and the `fontFamily` entries in the config
- Content: posts, categories and tags are static HTML and can be replaced with your own

## Ideas for extension

- Make the search box and tag filters functional with JavaScript
- Generate the post lists from a JSON file or a static-site generator (e.g. Eleventy or Astro)
- Add a dark mode with Tailwind's `dark:` variant

## License

MIT

## Author

[Sadia Sultana](https://github.com/Sadia-Sultana-Tithi)
