# Publishing and listing the server

How to release a new version and appear in MCP catalogs so the server is discoverable from
Claude, Cursor, LobeHub and others. The canonical source is the **official MCP registry**
(`registry.modelcontextprotocol.io`).

## Version sync (important)

The version lives in **three places and must match byte for byte**:

- `package.json` → `version`;
- `server.json` → root `version`;
- `server.json` → `packages[0].version`.

And `mcpName` in `package.json` must equal `name` in `server.json`
(`io.github.A1-x-Tech/mcp-google-business`). Pre-publish check — all three must print the
same `X.Y.Z`:

```bash
grep -n '"version"' package.json server.json
```

> ⚠️ `mcp-publisher` publishes the **root** `server.json.version`. If you bump npm +
> `packages[0].version` but leave the root stale, `npm publish` succeeds (it reads
> `package.json`) while `mcp-publisher publish` fails with a misleading
> `400 cannot publish duplicate version` — it is re-publishing the old root version.

## Release (all channels in one go)

Publishing to npm alone silently drifts from the other channels: `git push --follow-tags`
pushes the tag but does **not** create a GitHub Release, and the registry is immutable per
version (even a metadata-only change needs a bump).

1. Bump `version` in the three places (see above) and update `CHANGELOG.md`
   (move `[Unreleased]` into a dated section).
2. `npm publish` — runs `typecheck` + `test` + `build` (via `prepublishOnly` / `prepare`).
3. `git commit`, `git tag -a vX.Y.Z -m vX.Y.Z`, `git push origin main --follow-tags`.
4. **GitHub Release:** `gh release create vX.Y.Z --title vX.Y.Z --generate-notes --verify-tag`.
5. **Official MCP registry:**

```bash
brew install mcp-publisher                            # or a binary from modelcontextprotocol/registry releases
mcp-publisher logout                                  # login over a live token won't reissue it
mcp-publisher login github                            # token from MCP_GITHUB_TOKEN — see below
mcp-publisher publish                                 # from the repo root (where server.json lives)
```

> ⚠️ **Log in with a classic PAT from `MCP_GITHUB_TOKEN`.** `mcp-publisher login github` reads
> the token from that variable. Use a classic personal access token (`ghp_…`) with only the
> `read:org` scope, issued by an Owner of `A1-x-Tech`: the registry grants `io.github.A1-x-Tech/*`
> only to organization Owners (a private membership is fine). Unlike `--token`, the environment
> variable keeps the token out of argv and shell history.
>
> - Since 2026-12-06 the registry accepts only `ghp_…` and `github_pat_…` tokens
>   ([GHSA-gffq-g4jm-4rph](https://github.com/modelcontextprotocol/registry/security/advisories/GHSA-gffq-g4jm-4rph)):
>   `gh auth token` (`gho_…`) now fails with `401 … This type of token is not accepted`.
> - Without the variable, `login github` runs the device flow, which sees no organizations
>   ([registry#1468](https://github.com/modelcontextprotocol/registry/issues/1468)) and grants only the
>   personal namespace: `publish` then fails with
>   `403 Forbidden: You have permission to publish: io.github.<login>/*`.

### What the registry verifies

- **Namespace** — the `io.github.A1-x-Tech/*` name is confirmed by logging in with a GitHub
  account that has access to the `A1-x-Tech` organization.
- **npm package ownership** — the published `package.json` must carry `mcpName` equal to
  `name` from `server.json`. The package with that `mcpName` must already be on npm.

## LobeHub

1. Open [lobehub.com/mcp](https://lobehub.com/mcp) → **Submit MCP**.
2. Point it at `https://github.com/A1-x-Tech/mcp-google-business`. LobeHub pulls the README,
   the tool list and the install config (`npx -y mcp-google-business`) itself.
