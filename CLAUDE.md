# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

A read-only MCP server exposing Apple Mail on macOS. Two halves: a Swift helper (an `.app` bundle) that reads Mail's SQLite index and `.emlx` files, and a TypeScript MCP layer that drives it and parses the mail content.

This repository holds a second package, `packages/actions` (`@redpop/apple-mail-actions-mcp`), the only code that moves mail: one tool `move_messages`, driven by its own signed Swift bundle that talks to Mail through Apple Events. The package at the root stays read-only and ships none of it. See "The actions package" below.

## Commands

```bash
npm test                                  # full vitest suite
npx vitest run tests/policy.test.ts       # one file
npx vitest run -t "name fragment"         # one test by name
npm run typecheck                         # tsc --noEmit (src/ and tests/)
npm run build                             # tsc -> dist/ (src/ only)
npm run build:helper                      # swift/build.sh -> bin/Mail MCP Helper (Dev).app
npm run test:swift                        # swift test for swift/ and packages/actions/swift
node scripts/sync-versions.mjs            # package.json version -> server.json, manifest.json, Swift, and the same files of packages/actions
npm run build --workspace packages/actions               # tsc -> packages/actions/dist/
npm run build:helper --workspace packages/actions        # packages/actions/swift/build.sh -> packages/actions/bin/Mail MCP Actions (Dev).app
npm run test:swift --workspace packages/actions          # swift test for the actions bundle
```

Releases run only in CI: `release.yml` (tag `v*`), `release-candidate.yml` (manual, publishes nothing) and `registry.yml` (MCP Registry retry), all in the `release` environment except `registry.yml`. They call the scripts in `scripts/release/`; `docs/releasing.md` has the process. `ci.yml` runs `verify-bundle.sh` against both ad-hoc bundles and expects it to fail, and validates both manifests. Every release step of `packages/actions` is gated on `scripts/release/actions-enabled.sh`: while its `package.json` says `"private": true`, a tag releases only the read package. The maintainer removes `private` by hand; agents do not.

Run the built server against your local helper:

```bash
APPLE_MAIL_HELPER_PATH="$PWD/bin/Mail MCP Helper (Dev).app" node dist/index.js doctor
```

After changing `swift/`, run `npm run build:helper` and restart the client. After changing `src/`, run `npm run build` and restart the client; it loads `dist/index.js` once at startup.

`vitest.config.ts` pins `TZ=Europe/Berlin`. Date tests assert literal offsets; do not make them timezone-agnostic.

Agents must not run `setup`, grant Full Disk Access, or sign with a Developer ID. Granting access to the Dev bundle is a manual step by the maintainer.

Agents may bump the version and push the release tag, but only when the maintainer says "release x.y.z" in chat (this narrows the global "only Martin runs releases" for this repository). On an up-to-date `main` with a clean tree, run `npm version x.y.z` and `git push --follow-tags`; that version commit is the only direct push to `main` an agent may make. The release then waits for the maintainer's approval in the `release` environment. Agents never approve a run, never change the environment, its reviewers, the tag ruleset or the secrets, and never check a release candidate on the Mac (that needs a Full Disk Access grant).

## The architecture constraint that explains everything

Apple Mail's files under `~/Library/Mail` need Full Disk Access (FDA). macOS attributes that permission to the **responsible process**, which for a child of a GUI client or terminal is the client or terminal. Granting FDA to either would hand them every protected file on the Mac.

The helper therefore **disclaims responsibility at startup**: it re-execs itself with `responsibility_spawnattrs_setdisclaim` (resolved through `dlsym`), so it becomes its own responsible process and the grant attaches to it alone. It runs as a long-lived child (`mail-helper serve`) speaking NDJSON over stdin/stdout.

The helper is a `.app` bundle, not a bare binary, because the bundle spike (2026-10-25) showed that for a bundle the grant binds to **bundle id plus designated requirement, not to the path**. Moving, copying or updating the bundle keeps the grant. There is no install step and no fixed install path: Node starts the bundle where npm or MCPB put it. An ad-hoc build carrying the same bundle id, at any path, switches the user's grant off. That is why there are three bundle ids (below).

Consequences:

- `HelperRunner.run(command, payload): Promise<unknown>` is the seam. `src/tools/*.ts` and the tool tests use a fake behind it. Keep it intact.
- The helper holds FDA, so everything that can be done without FDA is done in Node: MIME, HTML to text, quote stripping, security-mail detection, body scan, cursor handling, policy computation.
- Node computes `allowedMailboxIds` from configuration and sends it with every read command; the helper requires it and restricts every query to it.

`docs/architecture.md` has the details and the measurements.

## Invariants that are easy to break

**stdout is protocol-only, on both legs.** Between client and Node it carries MCP messages; between Node and the helper it carries NDJSON. Logging goes to stderr. A stray `console.log` in `src/` corrupts the first leg; a stray `print()` in the helper corrupts the second. `setup` and `doctor` are separate CLI modes (`src/cli/`) and may write to stdout; the server mode may not.

**No free SQL, no path parameters in the helper.** The helper has a fixed command set (`hello`, `probe`, `list-mailboxes`, `search`, `get-messages`, `thread`, `index-feed`, `index-gids`, `locate`), parameterised queries only, and derives `.emlx` paths itself (checked with `realpath` under `~/Library/Mail`). A path or SQL fragment from the caller would turn it into a file or database oracle for any local process. Tests pass the mail root through the library API; the executable knows only `~/Library/Mail`. There is deliberately no `APPLE_MAIL_ROOT`.

**Node parses untrusted MIME, never Swift.** The helper does not even strip the `.emlx` length frame. A parser bug must hit a process without special rights.

**Security-relevant settings come from the environment, never from tool parameters.** Adding a tool parameter that widens access (accounts, junk, security mails, limits) breaks the prompt-injection model.

**Three bundle ids, never shared.** Release `io.github.redpop.apple-mail-mcp.mail-helper` (name "Mail MCP Helper", Developer ID, CI only), `...mail-helper.dev` ("Mail MCP Helper (Dev)", Apple Development), `...mail-helper.adhoc` ("Mail MCP Helper (Ad hoc)"). The team id and ids live in `src/signing.ts` and `swift/build.sh`; `tests/signing.test.ts` checks they match. `build.sh` refuses the release id unless `CI=true`.

**Never sign with Developer ID locally** and never ad-hoc sign at a path that already holds a grant. Do not read release secrets, unlock keychains, or write private keys to disk.

**Fixtures use reserved domains only:** `example.com`, `example.org`, `example.net`, `*.test`. Never a real person's address or domain, in tests, fixtures or docs. `tests/docs.test.ts` enforces this for the docs and keeps an allowlist of platform and package domains.

**Docs and config stay in step.** Every `APPLE_MAIL_*` variable named in `src/config.ts` must appear in the README table (`tests/docs.test.ts`).

**Comments are in German, ASCII-transliterated** (`ae`, `oe`, `ue`, `ss`). User-facing text, error messages, docs and commit messages are in English.

**The helper's JSON is a contract with golden files.** `tests/fixtures/contract/*.json` hold one response per helper command plus one error, produced from the Swift fixture by `swift/Tests/MailHelperCoreTests/ContractTests.swift`; `tests/contract.test.ts` parses them with strict variants of the `src/schemas.ts` schemas, so a key Swift sends but Node does not declare fails. After changing a response shape, regenerate with `UPDATE_CONTRACT=1 npm run test:swift`, review the diff and commit it; without the variable the Swift test compares against the committed files. `osVersion` and `helperVersion` are replaced by `0.0.0` placeholders.

**Errors are mapped, not thrown raw.** `src/errors.ts` maps every code to an English sentence for the model; `respond()` is the only place errors become tool results. Never a stack trace, never user data in the details. A new helper error code needs a message there.

**Invalid configuration does not stop the server.** It starts and answers every tool call with `CONFIG_INVALID`. Invalid config never falls back to "allow all".

## The actions package

`packages/actions` is an npm workspace with its own `package.json`, `manifest.json` (MCPB), `server.json` (MCP Registry name `io.github.redpop/apple-mail-actions-mcp`), `plugin/` and docs. It pins `@redpop/apple-mail-mcp` exactly, imports its `dist/` (vitest aliases that to `src/`) and uses its helper for reading. The design is in `docs/superpowers/specs/2026-11-04-mail-actions-design.md` (local only).

- **Two bundles, never one.** The read helper has Full Disk Access and no Apple-Events permission. The actions bundle "Mail MCP Actions" (`packages/actions/swift/`) has Automation for Mail and no Full Disk Access. It disclaims responsibility like the helper, has the fixed commands `hello`, `permission`, `request-permission` (only for `setup`) and `move`, never sees mail content, and builds no script from unchecked names.
- **Three more bundle ids, never shared with the helper's.** `io.github.redpop.apple-mail-mcp.mail-actions` (Developer ID, CI only), `...mail-actions.dev` (Apple Development), `...mail-actions.adhoc`. They live in `packages/actions/src/bundle.ts` and `packages/actions/swift/build.sh`; `packages/actions/tests/signing.test.ts` checks they match. Same rules as above: no Developer ID locally, no ad-hoc signing at a path that holds a grant.
- **Settings come from the environment** (`APPLE_MAIL_ACCOUNTS` required, `APPLE_MAIL_MAX_MOVES`, `APPLE_MAIL_MOVE_EXCLUDE_TARGETS`, `APPLE_MAIL_ACTIONS_PATH`), never from tool parameters. Security mails are never moved, whatever `APPLE_MAIL_SHOW_SECURITY_MAILS` says.
- **A status describes Mail's local state, not the mail server.** Moves are sequential, never retried, locked for 5 minutes per message.
- **Docs in step.** `packages/actions/tests/docs.test.ts` checks that every variable of `packages/actions/src/config.ts` is in its README table and that the manifest matches the config. The plugin's pin follows npm seven days after a release, like the read plugin's; `plugin-pin.yml` pins both plugins, one PR each.
- Agents do not run `setup` or `doctor` of this package either: both touch the real Automation permission.

## Dependencies worth knowing

`@modelcontextprotocol/server` **v2**, not the older `@modelcontextprotocol/sdk`. In v2, `registerTool`'s `inputSchema` is a complete `z.object({...})`, not a raw shape. zod is imported as `zod/v4`.

Tool `annotations` are functional: `readOnlyHint: true` lets hosts run the tools without a prompt per call. Behavioural guidance for the model belongs in the server `instructions` (`src/server.ts`), never in tool descriptions, where it reads as prompt injection.

Runtime dependencies are limited to `@modelcontextprotocol/server`, `zod`, `postal-mime`, `html-to-text` and `htmlparser2` (html-to-text's own parser, for the depth check in `src/mime.ts`; keep it on the major html-to-text uses). Add another only with a written reason in the PR.

## Scope

Four tools, `setup` and `doctor`. Moving lives only in `packages/actions` (`move_messages`, first released as 0.3.2 on 2026-11-12). Out on purpose in both packages: sending, drafts, deleting, flagging, `extract_links`, attachment text extraction, embeddings. Saving one attachment to a handover folder is opt-in in `packages/actions` (`save_attachment`, `APPLE_MAIL_SAVE_ATTACHMENTS`, off by default). Opt-in and off by default: the body index (`APPLE_MAIL_BODY_INDEX`, `src/bodyIndex/`), a plain-text copy of mail bodies on disk; see `SECURITY.md`. Latest release: 0.3.2 (2026-11-12), both packages, on npm (trusted publishing with provenance), as a GitHub release with both `.mcpb`, and in the MCP Registry; `plugin/` holds the Claude plugin for Claude Code (not Cowork or the desktop chat: Cowork starts plugin stdio servers in its Linux VM, chat ignores them; the `.mcpb` runs on the Mac and Desktop passes it to Cowork, so it stays part of every release); its npx pin follows npm seven days after a release, through a PR from `plugin-pin.yml` (`scripts/plugin-pin.mjs`), so an npm release cooldown does not block it. `docs/releasing.md` has the process.
