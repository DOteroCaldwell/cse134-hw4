# Reflection
Diego Otero-Caldwell

## What did you repeat by hand?

The provided shared skeleton of `<header>`, `<nav>`, and `<footer>` was copy/pasted into all
eight pages. Every page got the same logo, site name, four nav links, and the same copyright 
footer. The `<head>` was nearly as repetitive: only the `<title>`, the `<meta name="description">`, 
the page-specific stylesheet, and the `aria-current="page"` marker differed. By the fourth family page I was
copying an existing file and editing three lines. It works, but would be a nightmare to maintian: 
for example, if the Society adds a "Contact" link, I would have to open and edit eight files (and 
hope I don't miss one).

## What broke when you moved a file?

All the paths. The moment content was moved into `guide/`, each link needed to be redone.
Guide pages all had to reach shared assets with `../styles/…` and `../images/…`, link
back to root pages with `../index.html`, and link to siblings (the prev/next
family links) with a bare filename like `blue.html`. Setting up the pages to look like the templates
was some pretty straightforwards copy/pasting, but manging all the new paths gave the most headache. 
The case I had to be most mindful of was `404.html`: because the host serves
it for any missing URL, and relative paths would resolve against the bad URL, not
against `404.html`'s location. The fix is giving it root-relative links (`/styles/…`)
instead of relative ones. Maybe, I could have used absolute links everywhere by default,
but that wasn't the direction I went and there would probably be no benefit outside of moving 
pages around the site structure, which I don't want to be doing much more byhand anyways.

UPDATE: The autograder was having issues with the way `404.html` was using absolute links, so I went back
to relative. Netlify might be able to resolve this form me anyways (let's see).

## What would you want a tool to generate for you?

A layout template and link manager. Ideally I could write/update the header, nav, and footer once 
and have every page include them, so a nav change is one edit instead of eight. I would want the
nav to know which page it is on and set `aria-current` itself, and I would want
all asset paths to be computed from each page's location so I never have to hand-update `../` again.
Even beyond assets, all anchors to other pages in the site would be nice to have in one place, so that any
future site refactor can automatically update all affected anchors.
