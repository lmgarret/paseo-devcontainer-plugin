<p align="center"><img src="assets/devcontainers-logo.svg" width="96" alt="Dev Containers logo"></p>

# Paseo dev container plugin

A [Paseo](https://paseo.sh) plugin to start, stop and rebuild dev containers, keep the Paseo daemon inside each one running, and forward container ports to your machine, without opening VS Code.

See [OVERVIEW.md](OVERVIEW.md) for what it does and how it behaves.

## Requirements

- Paseo 0.16.1 or later, with plugins enabled (Settings → Plugins).
- Docker and the [`devcontainer` CLI](https://github.com/devcontainers/cli) on the machine running the Paseo daemon.

## Install

Install it on the daemon of the machine that runs Docker, not on a daemon inside a container:

```bash
paseo plugin install npm:@lmgarret/paseo-devcontainer-plugin
```

## Development

```bash
npm install
npm run typecheck
paseo plugin install "$PWD"
paseo plugin reload devcontainer-host   # after each change
paseo plugin logs devcontainer-host
```

Layout: `index.client.tsx` and `client/` run in the app, `index.server.ts` and `server/` run in the daemon, and `shared/` holds the RPC contracts used by both. `server/companion*.ts` and `server/worktree-guard.ts` are also copied into each container's Paseo home as the `devcontainer-companion` plugin, so they use Node built-ins and type imports only. `docs/worktrees.md` is read by the daemon at runtime and shown in the app as the worktrees guide, so keep it at that path.

## Releasing

Git tags are the version: `package.json` has none, and Paseo pins installs to a tag or commit. Either push a `vX.Y.Z` tag, or run the Release workflow from the Actions tab, which picks the next version from the commits since the last tag. Both create a GitHub release with a generated changelog. Then submit the new tag to the Paseo plugin registry.

## License

[MIT](LICENSE)

The Dev Containers logo is the [Fluent UI System Icons](https://github.com/microsoft/fluentui-system-icons) "Cube" icon, MIT, Copyright (c) Microsoft Corporation. This plugin is not affiliated with the Development Containers project.
