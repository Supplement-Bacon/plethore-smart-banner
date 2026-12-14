# Coding Assertions

There is no lint, test or build command and no CI on pull requests. Before opening a pull request:

| Order | Command | Checks |
| ----- | ------- | ------ |
| 1 | `cmp embed/embed.js dist/embed.js` | The deployed copy is byte-identical to the source |
| 2 | `node --check embed/embed.js` | The script parses |
| 3 | `for f in wordpress/*.php; do php -l "$f"; done` | The plugin PHP files parse (when PHP is installed) |

A shared behavior changed in one channel is changed in the other (`architecture.md`).
