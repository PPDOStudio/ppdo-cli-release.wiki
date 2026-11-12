# Installation

## What you need

- **Node.js 22.12 or later.** Node 24 LTS is recommended. Check with `node --version`.
- **Windows, macOS or Linux.** On Windows, token caches are encrypted with DPAPI.

## Install

ppdo-cli is on npm as [`@ppdostudio/ppdo-cli`](https://www.npmjs.com/package/@ppdostudio/ppdo-cli). The command it installs is `ppdo-cli`. While ppdo-cli is in beta, install the `beta` tag:

```
npm install -g @ppdostudio/ppdo-cli@beta
ppdo-cli --version
```

To try it without installing:

```
npx @ppdostudio/ppdo-cli@beta --help
```

Next: [Quick start](Quick-Start).

## Update

Run the install command again. It replaces the installed version:

```
npm install -g @ppdostudio/ppdo-cli@beta
```

See what changed in [CHANGELOG.md](https://github.com/PPDOStudio/ppdo-cli-release/blob/main/CHANGELOG.md).

## Uninstall

```
npm uninstall -g @ppdostudio/ppdo-cli
```

Your configuration and token caches stay in their folders (see [Configuration files](Configuration-Files#where-the-files-are)). Delete those folders too if you want nothing left behind. To remove the agent skills, run `ppdo-cli skills uninstall` before you uninstall.

## Install from a GitHub release

Each release is also on the [Releases](https://github.com/PPDOStudio/ppdo-cli-release/releases) page, as `ppdostudio-ppdo-cli-<version>.tgz` with its checksum in `SHA256SUMS`. It is the same file that is on npm.

```
npm install -g ./ppdostudio-ppdo-cli-<version>.tgz
```

To check the file first, compare its SHA-256 with the line in `SHA256SUMS`: `sha256sum -c SHA256SUMS` in bash, or `Get-FileHash <file> -Algorithm SHA256` in PowerShell (the case of the letters doesn't matter).

## The earlier package name

The very first beta was published as `ppdo-cli`, without the `@ppdostudio` scope. That package is deprecated. If you installed it, switch over. Both install a `ppdo-cli` command, so remove the old one first:

```
npm uninstall -g ppdo-cli
npm install -g @ppdostudio/ppdo-cli@beta
```

Your configuration and sign-ins are not affected.
