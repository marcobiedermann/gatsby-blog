# Gatsby Blog

[![codecov](https://img.shields.io/codecov/c/gh/marcobiedermann/gatsby-blog)](https://codecov.io/gh/marcobiedermann/gatsby-blog)
[![dependencies Status](https://img.shields.io/david/marcobiedermann/gatsby-blog)](https://david-dm.org/marcobiedermann/gatsby-blog)
[![devDependencies Status](https://img.shields.io/david/dev/marcobiedermann/gatsby-blog)](https://david-dm.org/marcobiedermann/gatsby-blog?type=dev)
![GitHub Workflow Status](https://img.shields.io/github/workflow/status/marcobiedermann/gatsby-blog/CI)

A starter for [Gatsby](https://www.gatsbyjs.com/) blog powered by Markdown.

## Table of Contents

- [Features](#features)
- [Setup](#setup)
- [Usage](#usage)
- [License](#license)

## Features

- Write posts in [Markdown](https://en.wikipedia.org/wiki/Markdown)
- Group posts by tag
- Use [embeds](https://github.com/MichaelDeBoey/gatsby-remark-embedder) inside posts
- Yearly archive
- Code [syntax highlight](https://prismjs.com/)

## Setup

Install dependencies.

```sh
npm install
```

## Usage

### Clean

Remove the `.cache` and `/public` directories.

```sh
npm run clean
```

### Development

Start a hot-reloading development environment accessible by default at `http://localhost:8000`.

```sh
npm run develop
```

### Format

Format code using [Prettier](https://prettier.io/).

```sh
npm run format
```

### Production

Perform an optimized production build for your static files.

```sh
npm run build
```

### Serving

Start a local HTTP server for testing your built site. Remember to build your site using `npm run build` before using this command.

```sh
npm run serve
```

### Deployment

The site is deployed to GitHub Pages on every push to `main`, at https://marcobiedermann.github.io/gatsby-blog/. Links from the previous Netlify deployment at the domain root (e.g. `/blog/...`) no longer resolve; use the `/gatsby-blog/` prefix instead.

Production builds for GitHub Pages set `PATH_PREFIX_ENABLED=true`, which applies the `/gatsby-blog` path prefix. Local development does not.

## License

[MIT](LICENSE) © [Marco Biedermann](https://github.com/marcobiedermann)
