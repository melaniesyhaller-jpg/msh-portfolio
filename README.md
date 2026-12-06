# Melanie Sy Haller — art portfolio

A single-page portfolio site. Plain HTML, CSS and JavaScript — no build step,
no dependencies. Everything lives in `index.html`; images are in `images/`
and the two rotating boot videos are in `media/`.

## Putting it online

### Option A — the quick way (about a minute, no Git)

1. Go to https://app.netlify.com/drop
2. Drag this whole `msh-portfolio` folder onto the page.
3. Netlify gives you an address straight away. Sign in to keep it.

### Option B — GitHub + Netlify (changes deploy themselves)

Run these in Terminal on your Mac, one at a time:

    cd ~/Desktop/msh-portfolio
    git init
    git add .
    git commit -m "Portfolio site"
    gh repo create msh-portfolio --public --source=. --push

If `gh` is not installed, create an empty repo at github.com/new instead,
then run the two lines it shows you under "push an existing repository".

Then in Netlify: **Add new site → Import an existing project → GitHub →
msh-portfolio**. Leave the build command empty and set the publish
directory to `.` — `netlify.toml` already says so.

After that, any change pushed to GitHub goes live on its own.

## Updating the site

Ask Claude for the latest version. Replace `index.html`, `images/` and
`media/` with what you get, then:

    cd ~/Desktop/msh-portfolio
    git add .
    git commit -m "Update"
    git push
