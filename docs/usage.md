# Usage

Every option of the `linus` command, its JSON output, and how it recognises a comment. To install it, see the [README](../README.md#install).

```
linus [options] [path]
```

`path` is the repository to scan, by default the current folder. Linus looks at the lines each commit added and skips merge commits.

## Options

| Option | What it does |
|---|---|
| `--after <HH:MM>` | Start of the time window, inclusive. Default `00:00` |
| `--before <HH:MM>` | End of the time window, exclusive. Default `04:00`. The window may cross midnight: `--after 22:00 --before 06:00` |
| `--author <text>` | Keep authors whose name or email contains the text, in any case |
| `--since <date>`, `--until <date>` | Passed to `git log` as they are |
| `--path <glob>` | Keep files whose path in the repository matches. See [Path patterns](#path-patterns) |
| `--grep <regex>` | Keep comments that match a JavaScript regular expression. Case-sensitive |
| `--min-length <n>` | Shortest comment to keep, in characters. Default `3` |
| `--max-commits <n>` | Read at most `n` commits, whatever time they were made |
| `--all-branches` | Scan all refs, not just the current branch |
| `--json` | Print [JSON](#json) instead of cards |
| `--stats` | Print a summary after the comments. With `--json`, print only the summary |
| `--no-color` | No colour. Colour is also off when the output isn't a terminal, or when `NO_COLOR` is set and not empty |
| `-h`, `--help` | Show help |
| `-V`, `--version` | Show the version |

A wrong argument or a failing `git` prints one line, `linus: <message>`, to stderr and exits with status 1.

## Path patterns

| Pattern | Matches |
|---|---|
| `*`, `?` | Any text, or one character, within one folder |
| `**` | Any number of folders: `src/**/*.ts` |
| `{a,b}` | Either one: `**/*.{ts,tsx}` |
| `[ab]` | One character from the set |
| `\` | Takes the next character literally |

Upper and lower case differ, and `/` is the only separator, on Windows too. Wildcards also match names that start with a dot. A leading `!` or `#` has no special meaning. The rest follows [minimatch](https://github.com/isaacs/minimatch).

## JSON

`--json` prints one object per line for each comment, ready for a tool such as [jq](https://jqlang.org):

```sh
linus --json | jq -r .comment
```

| Field | Holds |
|---|---|
| `hash` | Short commit hash |
| `author`, `authorEmail` | Who wrote the commit |
| `date` | ISO 8601, in UTC |
| `localTime` | The author's local time, 24-hour: `02:47` |
| `filePath`, `lineNumber` | Where the comment was added |
| `comment` | The text, without the comment markers |
| `extension` | File extension in lower case without the dot, or empty |

With `--stats` you get a single object instead: `total`, `busiestHour`, `topAuthor`, `topFile` and `hourDistribution`.

## What counts as a comment

Linus picks the comment syntax by file name and reads line by line, so it guesses, and sometimes guesses wrong. Files it doesn't know are skipped. It knows:

- JavaScript, TypeScript, C, C++, C#, Java, Kotlin, Go, Swift, Rust and others with `//` and `/* */`
- Python, including `"""` docstrings, and Ruby
- shell, YAML, TOML, INI, Dockerfile, Makefile, Perl, R, Elixir, Julia and others with `#`
- HTML, XML, Markdown, Vue and Svelte, but only `<!-- -->`
- CSS, only `/* */`; SCSS, Sass and Less also have `//`
- Lua, SQL, Lisp dialects, LaTeX and Erlang

Some comments meant for tools are left out: `eslint-disable`, `@ts-ignore`, `prettier-ignore`, `noqa`, `type: ignore`, `rubocop:` and similar, and banners such as "do not edit". The list isn't complete. `biome-ignore`, for example, still shows up.
