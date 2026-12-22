<div align="center">

<img src="https://raw.githubusercontent.com/sultan-language/sultanc-vscode/main/icons/sultanc-logo.svg" alt="SultanC" width="80">

# cli

**Command-line argument parsing**

<img src="https://img.shields.io/badge/license-MIT-blue" alt="MIT">

[العربية](../../README.md) · **English**

</div>

Splits a program's arguments into options and positional arguments, following the usual command-line conventions, and answers questions about them.

## Features

- Long options and short options, each with an optional value after `=`
- `--` ends the options; everything after it is positional
- Parses the program's own arguments or any list of texts, which makes programs easy to test

## Installation

With [Supax](https://github.com/sultan-language/supax), in the project's directory:

```sh
supax add cli
```

## Modules

| Module | Arabic name | Contents |
|---|---|---|
| `cli` | `سطر_الأوامر` | The parser and its queries |

## Notes

- An option's value must be joined to it with `=`. A value separated by a space is read as a positional argument.
- Short options are not split: `-ab` is one option named `ab`.
- Help text and required options are left to the program.

## License

[MIT](../../LICENSE)
