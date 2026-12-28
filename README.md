# Tiny Crowd

[![A stadium of tiny pixel robots under a starry sky. Click to try Tiny Crowd.](preview.png)](https://targ1tefe.github.io/tiny-crowd/)

**[Try Tiny Crowd in your browser →](https://targ1tefe.github.io/tiny-crowd/)**

Type a short message or roll the die for an idea. Press **Send** and watch a wave of smiles travel from the back of the stadium to the front row. Use **Replay** to see it again or **New message** to start over.

All 10,000 bots are simulated in your browser. Your message stays on your device. The counter measures how many robots have reacted. It has no connection to GitHub traffic or visitor analytics.

## Run it offline

Download [index.html](https://raw.githubusercontent.com/targ1tefe/tiny-crowd/main/index.html) and open it in your browser. The whole app lives in that file, including the pixel art. There are no packages to install or servers to start.

## Make it yours

Open `index.html` in a text editor, make a change, save the file and refresh your browser.

| To change | Look for |
| --- | --- |
| Random messages | `ideas` |
| Robot colors | `palettes` |
| Pixel shapes | `robot` |
| Wave duration in milliseconds | `duration` |

The renderer draws faraway bots as tiny lights and uses larger pixel sprites for the front rows. Each bot gets a turn to react. With reduced motion enabled, the entire crowd reacts at once.
