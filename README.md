# SeekOut agent plugins

Connect a recruiting assistant to SeekOut to find candidates, plan roles and work with recruiting data using your organization's permissions.

| Client | Package |
| --- | --- |
| Google Antigravity | [Install SeekOut and try the three starters](plugins/antigravity/README.md) |
| Cursor and Grok Build | [Connect SeekOut and try the three starters](plugins/cursor/README.md) |

Install SeekOut in Antigravity from this repository:

```sh
agy plugin install https://github.com/Zipstorm/plugins
```

The [distribution guide](docs/distribution.md) describes how to install a particular revision and export an Agent Plugins 1.0 package. [SeekOut documentation](https://docs.seekout.com) · [Support](https://support.seekout.com)

The plugins are licensed under [Apache-2.0](LICENSE). The same file records the license of each third-party file under a `Files:` header.

The `scripts/` and `docs/` folders and `.github/` are repository tooling for maintainers. They are not part of the plugins, and Antigravity doesn't load them.
