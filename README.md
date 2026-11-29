# Jonathan Gruen · Personal Website

Personal portfolio site for Jonathan Gruen, avionics electrical engineer, live at **https://jonathangruen.github.io**. It is a static site: plain HTML and CSS, with no build step, framework or dependencies. It is ready to host on GitHub Pages.

## Project structure

```
jonathangruen.github.io/
├── index.html       # Page content and markup
├── style.css        # All styles (colors, type, layout, responsive rules)
├── JonathanGruenResume.pdf       # Your resume. Add this yourself (see below)
└── README.md
```

The page links to `resume.pdf` in two places (the header and the contact section). Add a résumé-only PDF with that exact file name to the project folder, or the links will return a 404.

## Running locally

Serve the folder with Python's built-in web server. This matches how the live site behaves, including relative links and the copy-email button.

Python 3 is preinstalled on macOS and most Linux systems. On Windows, install it from [python.org](https://www.python.org/downloads/) if `py --version` doesn't work.

```bash
# macOS / Linux
cd path/to/this/folder
python3 -m http.server 8000

# Windows (PowerShell or Command Prompt)
cd path\to\this\folder
py -m http.server 8000
```

When the server is running, it prints something like this:

```
Serving HTTP on 0.0.0.0 port 8000 (http://0.0.0.0:8000/) ...
127.0.0.1 - - [28/Nov/2026 20:22:35] "GET / HTTP/1.1" 200 -
127.0.0.1 - - [28/Nov/2026 20:22:35] "GET /style.css HTTP/1.1" 200 -
```

Open http://localhost:8000 in your browser. Each page request shows up as a new line in the terminal. Press `Ctrl+C` to stop the server.

Run the command from the folder that contains `index.html`. If you start it from anywhere else, you'll see a file listing instead of the site.

> The page loads fonts from Google Fonts, so you need an internet connection for the fonts to appear. Without one, the page falls back to Georgia and your system sans-serif font.


## License

© 2026 Jonathan Gruen. All rights reserved.
