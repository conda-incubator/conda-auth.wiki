With the second release of this plugin, we want to add support for token based authentication. This will allow us to support services such as [anaconda.org](https://anaconda.org) and [prefix.dev](https://prefix.dev).

## Features

- Support for anaconda.org and prefix.dev via tokens
- `conda auth login <channel>` receives an additional `--token` option

## Impacts

This release provides a way forward for potentially deprecated the usage of [CondaHTTPAuth](https://github.com/conda/conda/blob/2d50beb52dcaa6d07c770b81ea5deb281497d167/conda/gateways/connection/session.py#L209) because both HTTP Basic Authentication and anaconda.org token authentication will be supported by this plugin.