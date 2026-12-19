# Ronit Mahawar’s pixel-art profile

A responsive profile card for Ronit Mahawar, an AI/ML and full-stack developer. It shows my skills, links to GitHub, LinkedIn and my portfolio, and lists my three most recently updated public GitHub repositories.

The page lives in [index.html](index.html). It uses HTML, CSS, vanilla JavaScript, Canvas and inline SVG. There’s no build step or package installation.

## Run locally

Open `index.html` in a browser. For a consistent browser storage origin when testing themes and caching, run this command from the repository root with Python 3 installed.

```sh
python3 -m http.server 8000 --bind 127.0.0.1
```

Visit [localhost on port 8000](http://127.0.0.1:8000/). Press **Ctrl+C** in the terminal to stop the server.

The profile and artwork work offline. The Silkscreen font loads from Google Fonts with a local fallback. Fresh project data requires a connection to GitHub.

## Features

- **Pixel art.** The banner switches between a sunny lake and a moonlit scene. The illustrated avatar falls back to `RM`. Three inventory tiles show Python & ML, React/Node.js and LLM apps (RAG).
- **Responsive layout.** The card stacks through 768px. Wider screens place the profile and skills beside the links and projects.
- **Light and dark modes.** The page reads the system preference before the first paint. A keyboard-accessible toggle saves an explicit choice in `localStorage`. With storage blocked, the choice lasts until reload.
- **Latest projects.** The [GitHub REST request](https://api.github.com/users/Ronit-Mahawar/repos?sort=updated&direction=desc&per_page=3) returns up to three public repositories, newest update first. Each entry links to its repository and shows its description and language, with fallbacks for missing values.
- **Loading and recovery.** A skeleton appears while the request runs. The page handles empty results, offline use, a 12-second timeout and GitHub errors. It caches successful results in `sessionStorage` for 10 minutes and pauses retries during a rate limit.
- **Accessibility.** Visible focus rings, labelled controls, screen reader status messages and reduced-motion support cover keyboard navigation and dynamic updates.

## What I tested and how

I used Chrome with Playwright for browser checks and axe-core for automated accessibility scans. I also checked the live GitHub response and simulated failures with intercepted requests. These checks ran outside the repository. The table explains how to repeat them.

| Area | How I checked it | Result |
| --- | --- | --- |
| Layout | Set the viewport to 320px, 768px and 1440px. Repeated with the root font size set to 200%. | No horizontal overflow. One column at 320px and 768px, two at 1440px. |
| Contrast | Measured rendered text and background colours in both themes and sampled the heading during a theme change. | Minimum measured text contrast was 7.87:1 in light mode and 10.02:1 in dark mode. The heading stayed legible during the switch. |
| Keyboard and accessible names | Used Tab, Enter and Space. Inspected Chrome’s accessibility tree and ran axe-core in both themes. | Focus moved from the toggle through the profile links to the projects. Labels, toggle state and project status were exposed. The scans reported no violations. |
| Theme and motion | Emulated light, dark and reduced-motion preferences. Changed the OS preference before and after choosing a theme, reloaded, then blocked storage. | The OS controlled the initial theme. A saved choice took priority. The toggle still worked without storage. Reduced motion disabled the crossfade and skeleton animation. |
| Live data and cache | Compared the displayed names and links with the API response. Reloaded in the same tab, then aged the stored timestamp past 10 minutes. | The page reused fresh data and fetched again after expiry. Missing fields had readable fallbacks. |
| Slow, offline and empty responses | Delayed GitHub requests, held one beyond 12 seconds, switched Chrome offline and returned an empty array. Stalled the font request separately. | Loading, timeout, offline and empty states appeared as expected. Retry recovered after reconnection. A slow font did not block the page. |
| Rate limits and errors | Simulated a rate-limited 403 with a retry delay, a separate access-denied 403 and a 500 response. Reloaded during the delay. | Messages distinguished the failures. Reloading respected the cooldown, and Retry worked after it ended. |
| Console | Monitored browser logs and uncaught exceptions during normal and failed requests. | No uncaught JavaScript errors. Chrome logged expected network errors during simulated failures. |

To repeat a network test in DevTools, clear the `latest-projects:Ronit-Mahawar` entry under **Application → Session Storage** before reloading. Otherwise the cache can hide the request. For a fresh theme test, remove `ronit-profile-theme` under **Local Storage**.

The accessibility checks used Chrome’s accessibility tree. Hands-on VoiceOver and NVDA testing is still pending.

## Screenshots

| View | Screenshot placeholder |
| --- | --- |
| Desktop · light · 1440px | Add `screenshots/desktop-light.png` |
| Desktop · dark · 1440px | Add `screenshots/desktop-dark.png` |
| Tablet · 768px | Add `screenshots/tablet.png` |
| Mobile · 320px | Add `screenshots/mobile.png` |

<!-- Replace the placeholders with these embeds once the screenshots exist.
![Light profile with a sunny lake and two columns](screenshots/desktop-light.png)
![Dark profile with a crescent moon above the lake](screenshots/desktop-dark.png)
![Single-column profile at tablet width](screenshots/tablet.png)
![Mobile profile with stacked links and projects](screenshots/mobile.png)
-->

## Publish on GitHub Pages

1. Push `index.html` and `README.md` to the root of the `main` branch.
2. Open [Settings → Pages](https://github.com/Ronit-Mahawar/avefoldAssignment/settings/pages) in the repository.
3. Under **Build and deployment**, select **Deploy from a branch**. Choose **main** and **/(root)**, then click **Save**.
4. Check the deployment in [Actions](https://github.com/Ronit-Mahawar/avefoldAssignment/actions). Once it succeeds, use **Visit site** in Pages settings to confirm the published URL.

The default project URL is [ronit-mahawar.github.io/avefoldAssignment/](https://ronit-mahawar.github.io/avefoldAssignment/). Subsequent pushes to `main` publish updates automatically. See [GitHub’s publishing source guide](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site) for configuration details.
