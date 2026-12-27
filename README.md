# Mikhael Bayla — Portfolio (Vue.js)

My web developer portfolio rebuilt as a Vue 3 + Vite single-page app with Bootstrap 5. Each section of the original `index.html` is a component. The Tools and Projects sections are rendered dynamically from local JSON files in `src/data/`.

## Developer

Mikhael Justine Z. Bayla

## Folder Structure

```
portfolio-vue/
├── index.html                    # page shell: title, meta description, Google Fonts, #app mount point
├── package.json                  # dependencies (vue, bootstrap) and npm scripts
├── vite.config.js                # Vite settings
├── .env.example                  # copy to .env and add your Formspree form ID
├── README.md
├── public/
│   └── assets/                   # images, served from /assets/...
│       ├── mikko.jpeg            # profile photo (Landing section)
│       ├── aurelia.png           # Aurelia Airways screenshot
│       ├── csp2-api-docs.png     # Capstone 2 Postman docs preview
│       └── csp3-drip.png         # Capstone 3 DRIP home page
└── src/
    ├── main.js                   # loads Bootstrap CSS, style.css, mounts App
    ├── App.vue                   # header, the five sections in page order, footer
    ├── assets/
    │   └── style.css             # portfolio styles (from the original index.css)
    ├── data/
    │   ├── projects.json         # Projects cards (the three capstones)
    │   └── tools.json            # Tools cards (name, description, SVG icon)
    └── components/
        ├── SiteHeader.vue        # sticky nav with section links
        ├── LandingSection.vue    # name, intro, buttons, profile photo
        ├── AboutSection.vue      # background story and quick facts
        ├── ToolsSection.vue      # loops over tools.json
        ├── ProjectsSection.vue   # loops over projects.json
        ├── ProjectCard.vue       # one project: screenshot, details, tags, links
        ├── ContactSection.vue    # email, GitHub link, contact form
        ├── ContactForm.vue       # message form that sends through Formspree
        └── SiteFooter.vue        # copyright and back-to-top link
```

Images go in `public/assets/` and are referenced as `/assets/filename` (without `public`).

## Running the Project

```bash
npm install
npm install bootstrap
npm run dev
```

To add a project, add an entry to `src/data/projects.json`. Leave `codeUrl`, `liveUrl` or `docsUrl` empty to hide that link. When a project has an `image` and a `docsUrl` (or `liveUrl`), its thumbnail opens that link.

Projects with an empty `image` show their name on a placeholder until you add a screenshot to `public/assets/`.

## Contact Form

The contact form sends messages through [Formspree](https://formspree.io), so no backend is needed.

1. Create a free Formspree account and a new form. Its endpoint looks like `https://formspree.io/f/abcdwxyz`.
2. Copy `.env.example` to `.env` and set `VITE_FORMSPREE_ID=abcdwxyz` (the part after `/f/`).
3. Restart `npm run dev`. When deploying (e.g. Vercel), add the same `VITE_FORMSPREE_ID` variable in the project's environment settings.

Until the ID is set, the form opens the visitor's email app with the message filled in.