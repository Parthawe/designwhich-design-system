# Contributing to Designwhich Design System

The web starter is for people who want to build a small interface with plain HTML, CSS, and JavaScript. Examples, documentation fixes, and reports from trying the starter in another project are welcome.

[Browse first issues](https://github.com/Parthawe/designwhich-design-system/issues?q=is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22) · [Report a problem](https://github.com/Parthawe/designwhich-design-system/issues/new)

## Start with a copy you can change

1. [Fork the repository](https://github.com/Parthawe/designwhich-design-system/fork), clone your fork, and create a branch.
2. Open `demo/index.html` to try the workbench. For Handoff, run the following from the repository root and visit [localhost:4195/handoff/](http://localhost:4195/handoff/).

   ```sh
   python3 -m http.server 4195 --bind 127.0.0.1
   ```

3. Try the smallest example that shows the problem or improvement. A useful report includes what you were trying to make, what you expected, and what happened.

## Find the right place to make a change

| If you're working on | Start here |
| --- | --- |
| An explanation or example for people using this repo | `README.md` or `docs/` |
| A component example in the workbench | `demo/` |
| Sample content and actions in Handoff | `handoff/` |
| Shared tokens, component styles, or interaction behavior | `src/` |

The [portfolio repository](https://github.com/Parthawe/Portfolio.github.io) maintains the source for the published packages. For a change to a shared component, token, or packaged example, describe the issue here first so the source and the starter can be updated together.

## Send a pull request

Open the pull request against this repo’s `main` branch for changes to its documentation. Link the issue if there is one. Describe what you changed and how you tried it. For a visible example, include a screenshot and check it with the keyboard in both light and dark appearances. Keep examples small enough that a reader can copy and adapt them.

This project uses the [MIT license](LICENSE).
