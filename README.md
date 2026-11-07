# Toss it

A tiny file-list component with a satisfying delete. Hit the trash icon on a file and the row turns into a sheet of paper, crumples into a ball, and gets tossed in an arc into the bin. Sometimes it clangs off the rim before rolling in. Hit **Restore** and the ball pops back out, flies home and uncrumples into the row.

[![Demo: a file crumples into a paper ball and is tossed into the trash](demo.jpg)](recording.mp4)

▶ **[Watch the demo video (recording.mp4)](recording.mp4)** · **[Try it live](https://starknightt.github.io/paper-toss/)**

## Run it

It's a single self-contained `index.html`: vanilla JS, Canvas and CSS, no build step.

- Open `index.html` in a browser and delete some files.
- Open `index.html#demo` for the looping auto demo.

Sound (synthesised with Web Audio) is off by default; turn it on with the speaker button. The Inter font loads from Google Fonts, so it falls back to the system font when offline.

## How it works

- The row is rasterised to a texture and folded on a 3D-lit triangle mesh, so the crumpled ball still shows the file's icon and name.
- The throw is a deterministic physics simulation with rim and floor collisions; the page searches for a throw that matches the intended outcome (rim bounce or clean swish) and replays it exactly.
- Remaining rows spring into place, and the header and trash counts roll to their new values.

Built with [Claude Code](https://claude.com/claude-code).

## License

[MIT](LICENSE)
