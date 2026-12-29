# Linus

[![License](https://img.shields.io/github/license/VladCuciureanu/Linus)](LICENSE) [![Node version](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fraw.githubusercontent.com%2FVladCuciureanu%2FLinus%2FHEAD%2Fpackage.json&query=%24.engines.node&label=node&color=339933)](https://nodejs.org)

The 3 AM comment finder. Linus walks a Git repository's history and collects every code comment added between midnight and 4 AM, in the author's local time. They are always unhinged and often prophetic.

<p align="center">
  <img src="docs/images/late-night-comments.png" width="650" alt="Linus lists three comments from a demo repository, each with its time, author, commit and file. At 3:21 AM: nobody knows why 3. do not make it 4, i tried 4. At 2:38 AM: if you are reading this, the limescale won. At 1:12 AM: the kettle needs a moment. so do i.">
</p>

## Install

Needs Node.js 26 or newer, and `git` on your `PATH`.

```sh
git clone https://github.com/VladCuciureanu/Linus.git
cd Linus
npm install
npm install -g .
```

The `linus` command is a link to this folder, so keep the folder. To try Linus without the last step, run `node src/main.ts` instead of `linus`.

## Use

Run it inside a repository, or give it a path:

```sh
linus
linus ~/src/legacy-billing --grep "why|sorry" --path "**/*.ts"
linus --after 22:00 --before 06:00 --stats
```

The second finds only comments in TypeScript files that say "why" or "sorry". The third moves the window to 10 PM until 6 AM and ends with a summary: the busiest hour, the most prolific night owl and the most commented file.

`linus --help` lists every option. [Usage](docs/usage.md) explains them, along with the JSON output and which languages Linus can read.

## Development

```sh
npm run check            # Biome, type check and tests
npm run format           # fix formatting and lint
npm run dev -- <path>    # run from source, restart on changes
```

## License

[MIT](LICENSE)
