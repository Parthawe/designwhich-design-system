# Designwhich Design System

A dependency-free web starter for designers and developers building with plain HTML, CSS, and JavaScript. It includes shared design tokens, reusable components, and examples you can inspect and adapt.

[Download the web starter ZIP](https://designwhich.works/guidelines/downloads/designwhich-web-library.zip) · [Try the component workbench](https://designwhich.works/guidelines/try/demo/index.html)

## See the system in use

![Handoff review queue with a featured checkout receipt review, status counts, search, and a list of handoffs](docs/assets/handoff-review-queue.jpg)

*Handoff’s review queue, captured from the starter. The queue shows what needs review, the detail page keeps evidence beside the decision, and the history records the outcome. The screens use the same tokens and components.*

## Run the starter

1. [Download the ZIP](https://designwhich.works/guidelines/downloads/designwhich-web-library.zip) and extract it.
2. Open `demo/index.html` in your browser to try the components and copy example markup. The workbench runs directly from the extracted files.
3. To run the Handoff example shown above, open a terminal in the extracted `designwhich-design-system` folder and start a local server:

   ```sh
   python3 -m http.server 4195 --bind 127.0.0.1
   ```

   Open [localhost:4195/handoff/](http://localhost:4195/handoff/). Handoff uses JavaScript modules and runs over HTTP.

Start with **Checkout receipt** in the review queue. Open the evidence, try recording a review decision, and check **History**. The records are sample data, and review decisions are saved in the current browser. To adapt the example, start with `handoff/catalog.js`, which holds the sample releases and evidence. See the [Handoff setup guide](handoff/README.md) or [download just the Handoff starter](https://designwhich.works/guidelines/downloads/designwhich-handoff-starter.zip).

## Use it in a project

Copy `src/tokens.css` and `src/components.css` into your project, or install directly from GitHub.

```sh
npm install github:Parthawe/designwhich-design-system
```

Load the tokens before the components and put `class="dw"` on the application shell. Import the optional script when using the theme selector or dialog triggers from the demo.

```js
import 'designwhich-design-system/tokens.css'
import 'designwhich-design-system/components.css'
import 'designwhich-design-system/interactions.js'
```

```html
<main class="dw">
  <section class="dw-card">
    <h1>Review a change</h1>
    <a class="dw-button" data-variant="primary" href="/review">Open review</a>
  </section>
</main>
```

The starter includes tokens, buttons and links, navigation, cards, glass surfaces, callouts, badges, field and status styles, disclosures, dialogs, tables, and media frames. The workbench lets you try buttons, forms, dialogs, surfaces, and AI review, then copy the markup for the current example. It also shows live color tokens in both appearances. The [portfolio component reference](https://designwhich.works/guidelines/#guidelines/components/topics) documents additional site-specific components and their source files.

## Fork or contribute

- **Adapt it for your own project.** [Fork this repo](https://github.com/Parthawe/designwhich-design-system/fork), clone your fork, and follow [Run the starter](#run-the-starter). If you’re starting from Handoff, replace the sample releases in `handoff/catalog.js` first.
- **Improve the starter.** A concrete place to begin is [showing how to give the starter a different accent color](https://github.com/Parthawe/designwhich-design-system/issues/1). The [contribution guide](CONTRIBUTING.md) covers local setup, where changes belong, and what to include in a pull request.

## Use the Codex skill

[Download the skill ZIP](https://designwhich.works/guidelines/downloads/designwhich-design-system-skill.zip) and unzip it. Copy the entire `designwhich-design-system` skill folder into your Codex skills directory, `~/.codex/skills` by default. Then invoke `$designwhich-design-system` when planning, building, or reviewing a project. The skill includes an offline copy of the Project Design Standard and component reference.

## Sources

The [portfolio repository](https://github.com/Parthawe/Portfolio.github.io) maintains the standard and library sources. The public packages contain the web starter, demo, skill, and published reference material, under the included MIT license. To export a release from the portfolio checkout, run `bun run design:package <export-directory>`. Packaging uses the system `zip` command.
