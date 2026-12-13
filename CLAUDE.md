# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repo is

translationWords is a checking tool for translationCore. It is a git submodule of the host app at `src/tC_apps/translationWords` (the host repo is three levels up, with its own `CLAUDE.md`). Remote: `github.com/unfoldingWord/translationWords`.

This repo contains almost no code. It holds:
- `index.js`: about 20 lines. It calls `connectTool('translationWords', { localeDir, api, reducer })` from `tc-tool` with the `Api`, `Container` and `reducers` of `checking-tool-wrapper`.
- `src/locale/*.json`: the tool's UI strings, one file per language.
- `__tests__/index.test.js`: a smoke test of the object that `index.js` exports.

All UI, checking logic, state and API behavior live in the `checking-tool-wrapper` npm package, which translationNotes uses too. To change behavior, work in that package (`node_modules/checking-tool-wrapper` in the host, which is often a local `.tgz` build). Don't add the change here.

## Dependencies resolve from the host

This repo has no `node_modules` of its own. When it runs inside translationCore, `tc-tool` and `checking-tool-wrapper` resolve from the host's `node_modules`. The `devDependencies` here are old (`checking-tool-wrapper` 1.0.0, `tc-tool` 3.0.2), and the host pins newer versions. Read the host's installed copy to know what the code actually does.

`index.js` picks `localeDir` by `NODE_ENV`. In production it is `static/tC_apps/translationWords/src/locale`, because the host's `craco.config.js` copies `src/tC_apps` into `build/static/tC_apps`. In development it is `./src/tC_apps/translationWords/src/locale`, relative to the host root.

## Commands

The host's `npm test` skips `src/tC_apps/`, so this repo's test doesn't run there. To run it here you need `npm i` in this folder first:
```bash
npm test            # eslint ./index.js && jest
```
The legacy Travis config (`.travis.yml`) runs the same steps on Node 8 and uploads the English locale to Crowdin (`gulp crowdin`, using the `CROWDIN_API_KEY` and `CROWDIN_PROJECT` env vars) on `master`/`develop`.

## Localization

- Edit only `src/locale/English-en_US.json`. The keys are read by `checking-tool-wrapper` through `translate('section.key')`, so a new key is needed here when the wrapper starts using one.
- Crowdin (`crowdin.yml`) produces the other language files from the English one.
- To copy new English keys into the other locale files as placeholders, run `npm run locales:tw-copy-missing` from the host root (details in the host's `.claude/rules/locales.md`). It edits files in this submodule, so commit them here. Don't commit the `locale-check-tw.log` file that it writes to the host root.

## Workflow

- Commits and PRs go to this submodule's repo. The host then gets a separate commit that bumps the submodule pointer. The PR template asks reviewers to check for accidental tool commits in host PRs.
- Version is in `package.json` (`version`). Recent releases bump it together with locale changes.

## warnings

after running tests, the node_modules folder must be removed or hidden since this is a submodule.  Otherwise translationCore will crash at runtime.
