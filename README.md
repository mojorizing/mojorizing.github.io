# Mojorizing — Engineering Digest

**Electronics · Software · Automotive Diagnostics · CNC Machining**

[Visit the live website](https://mojorizing.github.io/) | [Browse my GitHub repositories](https://github.com/mojorizing?tab=repositories)

## About

Engineering Digest is a personal technical publication and interactive workshop inspired by the layout of vintage computer magazines. It brings together engineering projects, technical notes, programming experiments and browser-based demonstrations.

## Topics

- **Automotive electronics:** Porsche Bosch Motronic, KTS-300 and diagnostic communications.
- **Embedded systems:** Parallax Propeller P1/P2, Spin, PASM and serial interfaces.
- **Instrumentation:** Rigol instruments, SCPI, waveform generation and logic analysis.
- **Software:** Lazarus, Free Pascal and engineering utilities.
- **CNC machining:** Tormach, PathPilot and spindle-camera alignment.

## Website features

- Technical magazine layout with light and dark themes.
- Searchable workshop topics and technical articles.
- Interactive raw binary NRZ waveform generator.
- Automatically loaded public GitHub repository listings.
- Responsive design for desktop and mobile browsers.

The initial articles and project descriptions are introductory material; additional documentation will be added as projects develop.

## Website structure

```text
index.html              Website homepage
README.md               Repository overview
.nojekyll               Disable Jekyll processing
css/magazine.css        Website styling
js/site.js              Search, themes, waveform and repository listing
articles/motronic.html  Introductory Motronic article
```

## Local preview

Clone or download this repository and open `index.html` in a web browser. No build process, package manager or server-side software is required. The public repository listing requires internet access and is subject to GitHub API rate limits.

## GitHub Pages deployment

1. Keep `index.html` and `.nojekyll` in the repository root.
2. Open **Settings → Pages** in this repository.
3. Under **Build and deployment**, choose **Deploy from a branch**.
4. Select `main` and `/ (root)`, then save.
5. Commit changes to `main` and check the deployment under **Actions**.
6. Open <https://mojorizing.github.io/>.

## License

See the repository's [LICENSE](LICENSE) file for license terms. Linked external projects may have their own licenses.
