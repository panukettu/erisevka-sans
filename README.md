# [Erisevka Sans](https://panukettu.github.io/erisevka-sans)

My proportional font for reading text.

It has the same letters as [Erisevka](https://github.com/panukettu/erisevka-monospace), my monospace font for terminals and editors, but each letter takes only the width it needs.

It is a customized build of [Iosevka](https://github.com/be5invis/Iosevka) 31.9.1.

| Weights          | Slopes  |
| ---------------- | ------- |
| Thin (100)       | Normal  |
| ExtraLight (200) | Oblique |
| Light (300)      | Italic  |
| SemiLight (350)  |         |
| Regular (400)    |         |
| Book (450)       |         |
| Medium (500)     |         |
| SemiBold (600)   |         |
| Bold (700)       |         |
| ExtraBold (800)  |         |
| Heavy (900)      |         |

## Download

| File                                                       | For                                  |
| ---------------------------------------------------------- | ------------------------------------ |
| [TTF](font/ttf/TTF-ErisevkaSans-31.9.1.zip)                | Windows, low-resolution screens      |
| [TTF Unhinted](font/ttf/TTF-Unhinted-ErisevkaSans-31.9.1.zip) | macOS, high-resolution screens    |
| [TTC](font/ttc/TTC-ErisevkaSans-31.9.1.zip)                | all styles in one file               |
| [WOFF2](web/WOFF2-ErisevkaSans-31.9.1.zip)                 | web, with CSS                        |
| [WOFF2 Unhinted](web/WOFF2-Unhinted-ErisevkaSans-31.9.1.zip) | web, with CSS, smaller files       |

## Usage

Terminals place text on a fixed grid, so use [Erisevka Term](https://github.com/panukettu/erisevka-monospace) there.

#### CSS

The web files use the name `Erisevka Sans Web`.

```css
@import "ErisevkaSans.css"; /* ErisevkaSans-Unhinted.css for unhinted */

body {
  font-family: "Erisevka Sans Web", sans-serif;
}

code,
pre {
  font-family: "Erisevka", monospace;
}
```

#### VSCode

```jsonc
// settings.json

"markdown.preview.fontFamily": "Erisevka Sans"
```

## License

[SIL Open Font License 1.1](LICENSE.md)
