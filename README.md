# Fluorite Theme for OpenCode

A deep purple dark theme for [OpenCode](https://opencode.ai), ported from the [Fluorite VSCode theme](https://github.com/Rnbsov/fluorite-theme).

## Color Palette

| Role | Dark | Light |
|------|------|-------|
| **Primary** | `#885cad` | `#7e3edb` |
| **Accent** | `#7e3edb` | `#ad85f5` |
| **Background** | `#16111b` | `#f5f0fa` |
| **Text** | `#d7d7d7` | `#2a1c36` |
| **Keywords** | `#de7fec` | `#a040b0` |
| **Functions** | `#8bcbff` | `#3a7ac0` |
| **Strings** | `#8bd789` | `#4a8a53` |
| **Types** | `#ad85f5` | `#6a3daa` |

## Installation

### User-wide

```sh
mkdir -p ~/.config/opencode/themes
cp fluorite.json ~/.config/opencode/themes/
```

### Project-specific

```sh
mkdir -p .opencode/themes
cp fluorite.json .opencode/themes/
```

### Activate

Set the theme in your `opencode.json`:

```json
{
  "$schema": "https://opencode.ai/config.json",
  "theme": "fluorite"
}
```

Or use the `/theme` command inside OpenCode and select `fluorite`.

## Credits

Based on [Fluorite Theme](https://github.com/Rnbsov/fluorite-theme) for VSCode by [Rnbsov](https://github.com/Rnbsov).

## License

[MIT](LICENSE)
