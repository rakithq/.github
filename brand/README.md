# Rakit logo files

This folder has the logos of Rakit and of each Rakit library.

| Folder | Logo |
| --- | --- |
| [rakit](rakit) | The Rakit family and the organization |
| [rakit-ui](rakit-ui) | Rakit UI |
| [rakit-audio](rakit-audio) | Rakit Audio |
| [rakit-template](rakit-template) | Rakit library template |

## Files

In each folder, `NAME` is the name of the folder.

| File | Use |
| --- | --- |
| `NAME-wordmark-light.svg`, `NAME-wordmark-dark.svg` | The mark with the name, for the top of a README or a page |
| `NAME-mark-light.svg`, `NAME-mark-dark.svg` | The mark alone, for icons and small spaces |
| `NAME-social-preview.svg` | The source of the social preview image |
| `png/NAME-mark-light-SIZE.png`, `png/NAME-mark-dark-SIZE.png` | The mark as PNG. `SIZE` is 16, 32, 64, 128, 256 or 512 pixels |
| `png/NAME-wordmark-light-240h.png`, `png/NAME-wordmark-dark-240h.png` | The wordmark as PNG, 240 pixels high |
| `png/NAME-social-preview.png` | The social preview image, 1280 x 640 pixels |

The end of the name tells the background:

- `-light` is for light backgrounds.
- `-dark` is for dark backgrounds.

Use the SVG files when you can. Use the PNG files only where SVG does not
work.

## The logo

The mark is four rounded tiles. Three tiles have the base color. The fourth
tile is the moving tile. It has the color of the library.

The wordmark is the word "rakit" and the name of the library, in lower case.
The library name has the library color. The font is Noto Sans Bold (SIL Open
Font License 1.1). The text is converted to paths, so you do not need the
font. The middle of the lower-case letters is at the middle of the mark.

In normal text, write the names with capital letters: "Rakit UI", "Rakit
Audio".

## Colors

| Use | Light background | Dark background |
| --- | --- | --- |
| Base tiles | `#1F2937` | `#E6EDF3` |
| The word "rakit" | `#1F2328` | `#F0F6FC` |
| Rakit and Rakit library template: tile | `#F97316` | `#F97316` |
| Rakit library template: text | `#EA580C` | `#F97316` |
| Rakit UI: tile and text | `#3B82F6` | `#3B82F6` |
| Rakit Audio: tile | `#0D9488` | `#0D9488` |
| Rakit Audio: text | `#0D9488` | `#14B8A6` |

Some text colors are different from the tile color. They give more contrast
with the background.

These colors are reserved for later libraries:

| Color | Library |
| --- | --- |
| Violet `#8B5CF6` | Rakit Renderer |
| Rose `#F43F5E` | Not assigned |
| Green `#16A34A` | Not assigned |

Orange is the color of the family. Editors will also use it.

## Rules

- Do not change the shape of the tiles, the spacing, the colors or the font.
- Keep a clear space around the logo. The clear space is as wide as one tile.
- Do not show the mark smaller than 16 pixels.
- Use the `-light` files only on light backgrounds and the `-dark` files only
  on dark backgrounds.

## Show the logo in a README

Copy the two wordmark files into the repository, for example into
`docs/images/logo/`. Then put this at the top of `README.md`. GitHub shows
the correct file for the light or the dark theme of the reader:

```html
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/logo/rakit-ui-wordmark-dark.svg">
  <img alt="Rakit UI" src="docs/images/logo/rakit-ui-wordmark-light.svg" height="72">
</picture>
```

## Social preview

GitHub does not read the social preview image from the files of a
repository. Upload `png/NAME-social-preview.png` in the settings of each
repository: **Settings > General > Social preview**.
