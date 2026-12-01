# Development

Developer documentation lives in the repository. This page only points to it.

| Document | Contents |
|---|---|
| [docs/DEVELOPMENT.md](https://github.com/KazeKaze93/sd-webui-style-organizer/blob/master/docs/DEVELOPMENT.md) | Architecture, repository layout, building the UI, host/iframe message bridge, write-route and Gradio auth, testing, pre-push quality gate, why AUTOMATIC1111 1.1.0 is the minimum |
| [docs/API.md](https://github.com/KazeKaze93/sd-webui-style-organizer/blob/master/docs/API.md) | HTTP routes under `/style_grid/` and generation-time wildcard behavior |
| [docs/CSV_FORMAT.md](https://github.com/KazeKaze93/sd-webui-style-organizer/blob/master/docs/CSV_FORMAT.md) | CSV discovery, parsing, categories, wildcards, combos |
| [ui/README.md](https://github.com/KazeKaze93/sd-webui-style-organizer/blob/master/ui/README.md) | The React panel bundle |
| [docs/screenshots/README.md](https://github.com/KazeKaze93/sd-webui-style-organizer/blob/master/docs/screenshots/README.md) | How the README screenshots are generated |
| [CHANGELOG.md](https://github.com/KazeKaze93/sd-webui-style-organizer/blob/master/CHANGELOG.md) | Release history |
| [SECURITY.md](https://github.com/KazeKaze93/sd-webui-style-organizer/blob/master/SECURITY.md) | Security policy |

## In short

- The panel UI is a React app in `ui/`, built with `npm run build`; the built `ui/dist/` is committed.
- Python logic runs inside the WebUI; there is no separate server process.
- There is no GitHub Actions CI. Quality checks run in a local pre-push hook; enable it after cloning with `git config core.hooksPath .githooks`.
