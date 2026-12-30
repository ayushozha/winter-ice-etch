# Ice Etch

Every winter, the village marks its frozen pond with a trail of stars. Slide from bank to bank and light each star.

[Open Ice Etch](https://winterlabs.srv1165436.hstgr.cloud/ice-etch/) · [Watch the 18-second film](https://winterlabs.srv1165436.hstgr.cloud/ice-etch/watch.html) · [Read the project notes](projects/ice-etch/README.md)

[![Ice Etch film poster](projects/ice-etch/poster.jpg)](https://winterlabs.srv1165436.hstgr.cloud/ice-etch/watch.html)

Built for [Jamference 7: Winter Traditions](https://itch.io/jam/jamference-ai-game-jam-hack-7). OpenAI Codex developed the project and tests at Ayush Ojha’s request. See the [full credits and limitations](projects/ice-etch/README.md) for the methods, data and tools used.

## Run locally

Use Node.js 22 or newer and Python 3.12 from the repository root. The browser build uses Node's built-in modules.

```sh
npm test
npm run build
npm start
```

Open [the local app](http://127.0.0.1:8090/ice-etch/). The server binds to loopback. The film streams from Winter Labs.

## Browser checks

In a Python virtual environment, run these commands after the build. The test starts its own server for desktop and mobile checks.

```sh
python -m pip install -r test/requirements.txt
python -m playwright install chromium
python test/flows.py ice-etch
```

To test the hosted app and film playback, run `python test/flows.py ice-etch --url https://winterlabs.srv1165436.hstgr.cloud --video`.

## Source and film

The [application source](projects/ice-etch/) matches the [deployed project snapshot](https://github.com/ayushozha/winter-labs-2026/tree/b21299f648ce3968fce68ecfe7f3cfbda9ffd1f2/projects/ice-etch/) byte for byte. The per-project build and test runner are adapted for this repository.

The [Motion Studio composition](https://github.com/ayushozha/winter-labs-2026/tree/b21299f648ce3968fce68ecfe7f3cfbda9ffd1f2/motion/ice-etch) includes the creative brief and render checks. [Download the MP4](https://winterlabs.srv1165436.hstgr.cloud/films/ice-etch.mp4). The film’s SHA-256 digest is `4adb0ec2e0481d6af0b5ed553356fe96ab7b2cf4eda9c9896f19c08e50a9166e`.
