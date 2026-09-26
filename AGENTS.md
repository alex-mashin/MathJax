# AGENTS.md — MathJax MediaWiki extension (v4.1)

MediaWiki parser-hook extension (`extension.json`, type `parserhook`). Renders TeX/MML in `<math>` tags via MathJax 4+. Requires PHP ≥7.4, MediaWiki ≥1.33. Standalone git repo → remote `git@github.com:alex-mashin/MathJax.git` (authoritative).

## This is its own project — don't commit into the wiki install
`extensions/MathJax/` has **its own `.git`, commits, and submodule set**, independent of the parent MediaWiki checkout. Commit to `MathJax` here; do not stage it from outside this directory (`workdir: extensions/MathJax`).

## Submodules (each a separate git repo)
- `tex2mml/` — MathJax 4 TeX→MathML CLI tool, **has its own authoritative instructions in `tex2mml/AGENTS.md`** (workflow, config-driven conversion, test traps). Do not duplicate; defer to it.
- `lualib/vendor/{ext,symmath,complex}` — pure-Lua math libraries registered as Scribunto paths (`MathJax::registerLua`).

## Verification: run BOTH suites manually before commit (no CI)
PHP + JS linters are separate and neither auto-runs the other. Both must pass on a committed change.
- PHP side → `composer test` runs, in order: `parallel-lint . --exclude vendor --exclude node_modules`, then `phpcs -p -s`, then `minus-x check .`. Fix with `composer fix`.
- JS/JSON/CSS side → `npm run test` (alias for `grunt test`) runs, in order: **eslint**, **stylelint** (`**/*.{css,less}`), then **banana-checker** against extension.json's MessagesDirs. Run from this directory; node_modules is present but lockfiles are gitignored here.
- No typecheck step exists anywhere (PHP or JS).

## Phpcs gotchas (.phpcs.xml)
MediaWiki codesniffer with: `lualib`, `node_modules`, `resources`, `vendor`, and the pattern `tex2mml.mjs` excluded; allowed variable prefixes are only `wgmj`/`wg`; one rule disabled. So PHP must be tab-indented (wikimedia style) — don't reformat to spaces, run phpcs instead of eyeballing.

## Engine selection & server-side rendering (`MathJax::engine()`, `src/MathJax.php:685`)
Picks an engine per config: `$wgmjServiceUrl` set → **Service**; else `$wgmjServerSide` true → **ServerSide**; otherwise **ClientSide**. Defaults (`extension.json`, prefix `wgmj`): Server/Client side + UseCDN on, ServiceUrl off.

## Config drives behavior, not code
- All MathJax settings live in `extension.json:config` (`merge_strategy array_replace_recursive`). The math-delimiter list and HTML tags to screen are built at runtime into regexes here (MathJax.php), so editing delimiters/skip-tags there changes which wikitext patterns get rewritten — don't hard-code them elsewhere.
- Free TeX environments, macros/pages/wikilinks: edit **MediaWiki messages**, not PHP constants (`$wgmjAddWikilinks` off by default). Keys referenced in `MathJax.php`: `mathjax-macros`, `mathjax-pages`, `mathjax-page-*`, `mathjax-params-N`, `mathjax-environments`.
- i18n is dual: keep both `i18n/<lang>.json` and the banana-format `i18n/MathJax.i18n.php` in sync when adding keys, or the banana-checker (part of `npm test`) fails. Current files: en + ru.

## Style
Tabs for PHP (`phpcs`, MediaWiki codesniffer) and JS/CSS (wikimedia eslint/stylelint configs). Lint before committing; don't hand-count whitespace.
