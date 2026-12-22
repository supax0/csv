<div align="center">

<img src="https://raw.githubusercontent.com/sultan-language/sultanc-vscode/main/icons/sultanc-logo.svg" alt="SultanC" width="80">

# csv

**Read and write CSV**

<img src="https://img.shields.io/badge/license-MIT-blue" alt="MIT">

[العربية](../../README.md) · **English**

</div>

Parses comma-separated text into records and fields in their original order, and writes them back with quotes only where they are needed.

## Features

- Follows RFC 4180: quoted fields, doubled quotes and line breaks inside quotes
- Access to any record or field by position
- Clear errors for malformed input

## Installation

With [Supax](https://github.com/sultan-language/supax), in the project's directory:

```sh
supax add csv
```

## Modules

| Module | Arabic name | Contents |
|---|---|---|
| `csv` | `سي_اس_في` | Parsing, writing and field access |

## Notes

- The separator is always a comma.
- The whole document is read into memory. A header row is an ordinary first record.

## License

[MIT](../../LICENSE)
