# On-Deck Alliance | Website

**International freelance project · Front-end development · 2026**

Website for On-Deck Alliance (ODA), an organization supporting youth and community initiatives through skateboarding in Toledo, Ohio, USA.

## My contribution

I received an existing website prototype and developed the user-facing screens from that starting point. My main focus was front-end implementation: translating the provided prototype into web pages, building layouts and styling, and working with the existing PHP application structure. The backend was largely inherited and was not the primary scope of my work.

## Website scope

- Institutional pages presenting ODA's mission, programs, events, and news.
- Public-facing interfaces for contact, program registration, volunteering, partnerships, and donations.
- Shared page structures and front-end styling for consistent navigation and presentation.
- The repository also contains existing server-side and administrative functionality; these are part of the application, rather than a claim of individual backend authorship.

## Technology stack

| Layer | Technologies |
| --- | --- |
| Front-end | HTML, CSS, JavaScript, Tailwind CSS 3 |
| Templates | PHP |
| Styling build | npm, PostCSS, Autoprefixer |

## Front-end development

The repository provides scripts for compiling its Tailwind CSS assets:

```bash
npm ci
npm run build
```

For development, use `npm run watch` to rebuild styles as files change. The PHP application requires its own runtime and configuration; the CSS build alone does not start a functioning backend or enable live integrations.

## Portfolio context

This repository documents a client project and my front-end contribution. It is not a standalone open-source product. Client branding, content, and assets are associated with their respective owners; publication and reuse should respect their permissions.
