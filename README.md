# Lucid Theme for Discord

A glassmorphism (frosted glass) CSS theme for [Legcord](https://github.com/Legcord/Legcord), inspired by the [Lucid theme for Spicetify](https://github.com/sancopanco/spicetify-lucid).

![Discord](https://img.shields.io/badge/Discord-Theme-5865F2?style=flat&logo=discord&logoColor=white)

## Features

- Frosted glass UI with customizable transparency
- Custom wallpaper background with blur effect
- Consistent semi-transparent panels across the entire interface
- Smooth transitions and hover effects
- Fully customizable via CSS variables

## Preview

![Lucid Theme Preview](preview.png)

## Installation

1. Copy `lucid-discord.css` to `~/.config/legcord/userAssets/`
2. Place your wallpaper image as `wallpaper.png` in the same directory
3. Enable the theme in Legcord settings

## Customization

Edit the CSS variables at the top of `lucid-discord.css`:

| Variable | Default | Description |
|---|---|---|
| `--lucid-accent` | `#4cb3ff` | Accent color |
| `--lucid-panel-alpha` | `0.15` | Panel transparency (0 = fully transparent, 1 = opaque) |
| `--lucid-bg-image` | `url(legcord://local/wallpaper.png)` | Background image (local path or URL) |
| `--lucid-bg-blur` | `12px` | Background blur amount |
| `--lucid-bg-brightness` | `0.55` | Background brightness |
| `--lucid-surface` | `15, 20, 30` | Base surface color (RGB) |

## Using a Web Image

To use an online image instead of a local file, change the background variable:

```css
--lucid-bg-image: url(https://example.com/your-image.jpg);
```

## License

MIT
