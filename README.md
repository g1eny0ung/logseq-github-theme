<!-- markdownlint-disable MD033 MD041 -->

<p align="center">
  <img src="https://raw.githubusercontent.com/g1eny0ung/logseq-github-theme/main/icon.png" alt="logo" height="128" />
</p>
<h1 align="center">logseq-github-theme</h1>

<p align="center">😻 GitHub themes for <a href="https://github.com/logseq/og">Logseq OG</a>, the file-based version of Logseq.</p>
<p align="center"><b>Now in Marketplace!</b> 🎉📢 You can install it via <b>Plugins -> Marketplace -> Themes</b>.</p>

> These themes target Logseq OG. We don't track changes in the database version of Logseq.
> The themes use [GitHub Primer](https://primer.style/) colors and don't support custom accent colors.

## Screenshots

| Light                                 |
| ------------------------------------- |
| ![light.png](./screenshots/light.png) |

| Dark                                | Dark Dimmed                                       |
| ----------------------------------- | ------------------------------------------------- |
| ![dark.png](./screenshots/dark.png) | ![dark-dimmed.png](./screenshots/dark-dimmed.png) |

## Manual Installation

Here's how to install manually (But in most cases you don't need to do this):

### Offline

Download a theme from [dist](./dist) (e.g. [light.css](./dist/light.css)) and save it as `logseq/custom.css` in your graph folder.

### Online

Add this line at the top of `logseq/custom.css`.

```css
@import url('https://cdn.jsdelivr.net/gh/g1eny0ung/logseq-github-theme@main/dist/light.css');
```

Alternatively, add this entry inside the existing braces in `logseq/config.edn`.

```edn
:custom-css-url "https://cdn.jsdelivr.net/gh/g1eny0ung/logseq-github-theme@main/dist/light.css"
```

## License

MIT

## Credits

Thanks to [github-vscode-theme](https://github.com/primer/github-vscode-theme) for the inspiration and logo.
