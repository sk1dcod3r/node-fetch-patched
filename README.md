# node-fetch-patched

Patched copies of [`node-fetch`](https://github.com/node-fetch/node-fetch) **2.7.0** and **3.3.2** with the fix for **CVE-2026-146588** ([GHSA-6xp2-w4qm-823q](https://github.com/advisories/GHSA-6xp2-w4qm-823q)). Install them in place of the official package through npm `overrides`.

## The vulnerability

On a redirect, node-fetch decides whether to keep `Authorization`, `WWW-Authenticate`, `Cookie` and `Cookie2` with `isDomainOrSubdomain()`. Up to 3.3.2 that function compares **hostnames only**, so a redirect from `https://api.example.com` to `https://api.example.com:8443` keeps the credentials. Anyone who runs a service on another port of the same host, and can trigger a redirect there (an open redirect is enough), receives them.

The upstream fix, [node-fetch/node-fetch#1924](https://github.com/node-fetch/node-fetch/pull/1924), also requires the ports to match. No upstream release contains it yet.

## What is in this repository

| Branch | Tag | Commit to pin | Contents |
|---|---|---|---|
| `v2` | `v2.7.0-patched.1` | `b18999e25b7dfdcc9839aca8c28b13b4c971d593` | node-fetch 2.7.0, fix backported to `lib/index.js`, `lib/index.mjs`, `lib/index.es.js` |
| `v3` | `v3.3.2-patched.1` | `60941b64f2989eb4a0f57eadd0d618dd2a1c3cf7` | node-fetch 3.3.2, `src/utils/is.js` changed exactly as in #1924 |

Each branch has three commits, so the change is easy to review:

1. `import node-fetch <version> from npm (unmodified)`: the published npm tarball, as is.
2. `fix: patch CVE-2026-146588`: the code change only (3 lines in `src/utils/is.js` on `v3`; the same 3 lines in each of the 3 bundles on `v2`).
3. `chore: package ... for git installs, add tests`: `package.json` (version, scripts, no devDependencies), tests, and a notice at the top of the README.

```bash
git log -p v3     # or v2
```

The version numbers use a prerelease suffix (`-patched.1`) so they can never be mistaken for an official release. Runtime dependencies are unchanged.

`main` has no `package.json`, so installing this repository without a commit fails instead of silently giving you the wrong major.

## Using it with npm `overrides`

Overrides apply only in the **root** `package.json` of the project you run `npm install` in. They do not reach consumers of a library you publish. Always pin the **full 40-character commit SHA** from the table above (see [Rules](#rules) for why).

First see where node-fetch comes from:

```bash
npm ls node-fetch --all
```

### Case 1: one major in the tree (most common)

All copies are 2.x (for example from `cross-fetch`, `gaxios`, `@mapbox/node-pre-gyp`):

```json
"overrides": {
  "node-fetch": "git+https://github.com/sk1dcod3r/node-fetch-patched.git#b18999e25b7dfdcc9839aca8c28b13b4c971d593"
}
```

All copies are 3.x:

```json
"overrides": {
  "node-fetch": "git+https://github.com/sk1dcod3r/node-fetch-patched.git#60941b64f2989eb4a0f57eadd0d618dd2a1c3cf7"
}
```

### Case 2: both majors in the tree

Scope each override to the package that pulls it in, using the names from `npm ls`:

```json
"overrides": {
  "cross-fetch": {
    "node-fetch": "git+https://github.com/sk1dcod3r/node-fetch-patched.git#b18999e25b7dfdcc9839aca8c28b13b4c971d593"
  },
  "some-esm-lib": {
    "node-fetch": "git+https://github.com/sk1dcod3r/node-fetch-patched.git#60941b64f2989eb4a0f57eadd0d618dd2a1c3cf7"
  }
}
```

### Case 3: node-fetch is your own direct dependency

An override for a direct dependency fails with `EOVERRIDE ... conflicts with direct dependency`. Change the dependency itself:

```json
"dependencies": {
  "node-fetch": "git+https://github.com/sk1dcod3r/node-fetch-patched.git#b18999e25b7dfdcc9839aca8c28b13b4c971d593"
}
```

If it also appears transitively, add `"node-fetch": "$node-fetch"` under `overrides` so every copy follows your direct dependency.

### Apply and check

```bash
rm -rf node_modules package-lock.json
npm install
npm ls node-fetch --all
```

Every node-fetch line must show `2.7.0-patched.1` or `3.3.2-patched.1`, and no line may say `invalid`.

## Rules

These come from testing the override forms with npm 10 and reading npm's dependency check (`@npmcli/arborist/lib/dep-valid.js`):

- **Pin the full commit SHA, never a tag or branch.** For a GitHub git dependency, npm compares commits only when the request names a full 40-character SHA. With `#v3.3.2-patched.1` npm treats any commit of this repository as a match, so a 3.x consumer can be deduplicated onto the 2.x copy. Tags can also be moved.
- **Do not use version-keyed overrides** such as `"node-fetch@3": "..."`. npm still checks the installed package against the original range (`^3.3.2`), and `3.3.2-patched.1` does not satisfy it, so the tree is reported `invalid`.
- **`npm ls` and `package-lock.json` show `git+ssh://git@github.com/...`.** This is how npm records every GitHub git URL. It does not mean SSH is used: for a public repository npm downloads an HTTPS tarball, so CI needs no SSH key.
- npm may call `git` to resolve a git dependency, so keep `git` in CI and Docker images (`apk add --no-cache git` on Alpine).
- Git dependencies have no `integrity` hash in the lockfile, and `npm` prints `skipping integrity check for git dependency`. The commit SHA is what pins the content.

## Tests

On each branch:

```bash
npm install --no-package-lock
npm test          # node --test, Node.js 18 or later
```

The tests check the redirect decision on its own (16 cases, in every bundle on `v2`) and end to end against two local HTTP servers: credentials are dropped on a redirect to another port and kept on a same-port redirect. Against the unpatched npm releases, 14 tests fail on `v2` and 5 on `v3`.

## When upstream releases a fix

Remove the override and upgrade `node-fetch` normally.

## License

MIT, same as node-fetch. See [LICENSE.md](LICENSE.md).
