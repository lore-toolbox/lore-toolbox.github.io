# lore-toolbox.github.io

The home page of [Lore Toolbox](https://lore-toolbox.github.io/), and two short links:

- https://lore-toolbox.github.io/demo leads to the online demo of Lore Builder.
- https://lore-toolbox.github.io/guide leads to its guide.

Both are published from [lore-builder](https://github.com/lore-toolbox/lore-builder), at every push. What follows the address is kept, such as `demo/?demo=brackenhold`. No repo of the organization should be named `demo` or `guide` and have its own site: it would take the place of the short link.

Plain HTML, no build step. The cards on the map of Saltmere, and the cards that each message brings, are copied from the demo world of Lore Builder (`demo/`): `CARDS` and `SAYS`, at the end of `index.html`. If that world changes, check them with `npx lore sim demo "the message"`. The title font is [Alegreya](https://github.com/huertatipografica/Alegreya), under the [SIL Open Font License](fonts/OFL.txt).
