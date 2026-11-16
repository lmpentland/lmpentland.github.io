# Michael Pentland — Portfolio

Source for my personal portfolio, live at **https://lmpentland.github.io**.

A hand-built, responsive single-page site (HTML, CSS, vanilla JavaScript) hosted on GitHub Pages. There's no build step: GitHub serves the files as they are.

## Structure

```
index.html            Page content (Home, About, Projects, Skills, Experience, Resume, Contact)
resume.pdf            Resume, linked and embedded on the page
assets/css/style.css  Styles: light/dark theme tokens, layout, responsive rules
assets/js/main.js     Mobile menu, theme toggle, active-section highlight
assets/img/           Favicon and project visuals
.nojekyll             Tells GitHub Pages to skip Jekyll processing
```

## Updating each quarter

- **Projects:** copy an `<article class="card project">` block in `index.html`, then edit the title, description, tech tags, learnings and link. Put screenshots in `assets/img/`.
- **Resume:** replace `resume.pdf`, keeping the same file name.
- **Photo:** replace `assets/img/profile.jpg` (square images work best).

## Preview locally

Open `index.html` in a browser, or run `python -m http.server` and visit http://localhost:8000.
