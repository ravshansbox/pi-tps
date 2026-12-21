# pi-tps

Tokens-per-second notification extension for pi.

## Install

```bash
pi install npm:@ravshansbox/pi-tps
```

Add `-l` to install it in project settings.

## Usage

Pi loads the extension from `./index.ts` and shows a TUI notification after each agent run with token counts, throughput, elapsed time, and cost.

For example, after an assistant response finishes, pi can show a notification such as `↑12k ↓1.4k ↯84.2 16.7s $0.031 • (anthropic) claude-sonnet • thinking off`.

## Development

```bash
pnpm install
pnpm run check
```

## Releases

A push to `main` that passes the release checks creates a release, even for docs or CI changes. Features and breaking changes keep their usual version bumps; other changes get a patch release. Rapid pushes can be combined into one release.
