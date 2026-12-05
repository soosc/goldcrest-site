# goldcrest-site

The website for [Goldcrest](https://github.com/soosc/goldcrest-desktop), the open-source meeting notetaker for macOS.
It's plain HTML and CSS with no build step. GitHub Pages serves this repo's `master` branch at
https://soosc.github.io/goldcrest-site/.

## Preview it

```sh
python3 -m http.server 8000
open http://localhost:8000
```

## Files

- `index.html`: the whole site, one page.
- `style.css`: its styles, with a dark theme that follows the system setting.
- `favicon.svg`: the logo, also used in the header and footer.
- `.nojekyll`: tells Pages to serve the files as they are, without running Jekyll.

Facts on the page come from the [desktop app's](https://github.com/soosc/goldcrest-desktop) and the
[server's](https://github.com/soosc/goldcrest) READMEs. When either one changes how something works, update the page to
match.
