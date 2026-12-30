# ChessFury

The web pages of ChessFury, a 3D chess game for iPhone where every capture is a fight.

- `index.html`: support and privacy, one file without scripts. GitHub Pages serves it at https://ericarman.github.io/chessfury/.
- `play/index.html`: the page behind an invitation, https://ericarman.github.io/chessfury/play/#CODE. It opens the game with the code, or leads to the store. The code stays in the browser, because browsers do not send what comes after the `#`.

When the game is in a store, put its address into `appStore` or `googlePlay` at the top of the script in `play/index.html`. Until then the page says that the game is not there yet.
