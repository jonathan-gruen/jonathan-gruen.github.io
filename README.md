# Jonathan Gruen · Personal Website

Personal portfolio site for Jonathan Gruen, avionics electrical engineer, live at **https://jonathangruen.github.io**. It is a static site: plain HTML and CSS, with no build step, framework or dependencies. It is ready to host on GitHub Pages.

![Screenshot of the site's opening section](screenshot.png)

## Project structure

```
jonathangruen.github.io/
├── index.html       # Home page
├── dragon.gif       # Animated capsule illustration (hero)
├── dragon-still.png # Still frame, shown when a visitor prefers reduced motion
├── style.css        # All styles
├── favicon.svg      # Browser-tab icon (plane)
├── resume.pdf       # Your résumé. Add this yourself (see below)
├── screenshot.png   # Optional: preview image shown in this README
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

## Troubleshooting

| What you see | Cause and fix |
|---|---|
| `OSError: [Errno 48] Address already in use` (or `Errno 98`) | Something else is using port 8000. Use another port, such as `python3 -m http.server 8080`, then open http://localhost:8080. |
| A list of files instead of the site | The server was started in the wrong folder. `cd` into the folder that contains `index.html` and start it again. |
| The page has no styling | `style.css` isn't next to `index.html`, or its file name is different. Both files must be in the same folder. |
| `"GET /favicon.ico HTTP/1.1" 404` in the terminal | Harmless. The site's icon is `favicon.svg`, but some browsers also ask for `favicon.ico` out of habit. If the plane icon is missing from the tab, check that `favicon.svg` is next to `index.html` and hard-refresh; browsers cache icons aggressively. |
| `"GET /resume.pdf HTTP/1.1" 404` | `resume.pdf` hasn't been added yet. See [Project structure](#project-structure). |
| Headings in Times or Georgia instead of Source Serif 4 | Google Fonts couldn't load. Check your internet connection. |
| "Copy email" doesn't work | Some browsers only allow clipboard access over `http://localhost` or `https://`. Use a local server, not a double-clicked file. |
| Changes don't show after saving | Hard-refresh the browser: `Cmd+Shift+R` on macOS, `Ctrl+Shift+R` on Windows and Linux. |

## Responsive behavior

The layout adapts to the screen width:

| Width | What changes |
|---|---|
| Over 900px | Full desktop layout: the hero text sits beside the animated capsule illustration, and each program card shows its summary panel next to Challenge / Approach / Outcome. |
| 900px and under | The hero and program cards stack into a single column. |
| 760px and under | The impact numbers form a 2×2 grid. Challenge / Approach / Outcome stack vertically. The Leadership and Contact menu links are hidden. |
| 480px and under | The Experience menu link is also hidden, so the Résumé button always fits on the menu bar. |

To test this in Chrome or Edge, open DevTools (`F12`), click the device toolbar icon (`Ctrl+Shift+M` on Windows and Linux, `Cmd+Shift+M` on macOS), and choose a phone size.

## Deploying to GitHub Pages

1. Create a new **public** repository named `jonathangruen.github.io`.
2. Add `index.html`, `style.css`, `favicon.svg`, `dragon.gif`, `dragon-still.png`, `resume.pdf`, `README.md` and (optionally) `screenshot.png` to the repository root, then commit and push:

   ```bash
   git init
   git add .
   git commit -m "Initial site"
   git branch -M main
   git remote add origin https://github.com/jonathangruen/jonathangruen.github.io.git
   git push -u origin main
   ```

3. In the repository on GitHub, go to **Settings → Pages**.
4. Under **Build and deployment**, set **Source** to **Deploy from a branch**, then choose `main` and `/ (root)`, and save.
5. After a minute or two the site is live at `https://jonathangruen.github.io`.

To update the site later, edit the files, commit and push. GitHub Pages redeploys automatically.

## Before publishing

- Confirm with your employer which program names and technical details can be shared publicly. Aerospace work can fall under export-control rules (ITAR or EAR) or company confidentiality policy.
- Use a résumé PDF that contains only your résumé. Leave out cover letters, notes and your phone number.

## License

© 2026 Jonathan Gruen. All rights reserved.
