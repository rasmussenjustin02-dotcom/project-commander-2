# Project Commander 2

[![License: Apache 2.0](https://img.shields.io/badge/License-Apache_2.0-blue.svg)](LICENSE)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)

**Project Commander 2** is the current version of Project Commander, succeeding the original project. It is an AI-powered project management tool built around the **NOVA** persona. It is designed to help people — especially those with ADHD and executive-function challenges — organize, complete, and back up projects without the usual friction.

> Community-driven and accessible for everyone.

## What's in this repository

| Path | Purpose |
|---|---|
| `index.html` | The Project Commander app — single-file build with projects, tasks, NOVA chat, automations, and backup |
| `launch.html` | First-run setup guide: connect OpenRouter, choose a model, and test chat |
| `cline-config.js` | Cline / OpenRouter configuration used by the setup flow |
| `.devcontainer/` | Development container configuration |
| `CONTRIBUTING.md` | How to contribute |
| `CODE_OF_CONDUCT.md` | Community standards |

The companion React Native app (Android and iOS) lives in [project-commander-2-app](https://github.com/rasmussenjustin02-dotcom/project-commander-2-app).

## Quick start

1. Open `index.html` in a browser to launch the app.
2. Open `launch.html` for the guided setup: enter an OpenRouter API key, choose a model, and run a test chat.
3. Your DashScope key for the app is entered in **Settings** and stored only in this browser's localStorage.

### API key handling

- The OpenRouter key is held only in the current page's memory. It is **not** saved in browser storage and must be re-entered after a reload.
- The selected model ID and guide visibility are saved in browser storage.
- The setup page sends chat requests directly from the browser to OpenRouter. Use it only for private local testing — not on a public or shared site.
- A deployed app should send requests through a backend that reads `OPENROUTER_API_KEY` from its server-side environment. Never commit real keys to source control.

## Contributing

Contributions of all kinds are welcome — code, design feedback, testing, accessibility improvements, and documentation. Start with [CONTRIBUTING.md](CONTRIBUTING.md), and check the open issues for something to pick up.

## Acknowledgements

Built with assistance from [GitHub Copilot](https://github.com/features/copilot) and [Hugging Face Chat](https://huggingface.co/chat).

## Code of Conduct

This project follows the [Contributor Covenant](CODE_OF_CONDUCT.md). Be kind, be respectful, and assume good intent.

## License

Released under the [Apache License 2.0](LICENSE).
