# Lucid Theme for Discord

A glassmorphism (frosted glass) CSS theme for [Legcord](https://github.com/Legcord/Legcord), inspired by the [Lucid theme for Spicetify](https://github.com/sanoojes/Spicetify-Lucid).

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

Legcord's data folder is `~/.config/legcord/` on Linux and `%APPDATA%\legcord\` on Windows. The steps below use the Linux path; on Windows, use the same subfolders.

1. Copy `lucid-discord.css` to `~/.config/legcord/themes/`
2. Copy the included [`wallpaper.png`](wallpaper.png) to `~/.config/legcord/userAssets/`, or use your own image with the same name
3. Restart Legcord. It imports the file into its own folder (`themes/Lucid-BD/`) and removes the loose copy
4. Enable **Lucid** in Legcord's theme settings (imported themes start disabled)

To update, repeat steps 1, 3 and 4. To customize the installed theme, edit `~/.config/legcord/themes/Lucid-BD/src.css` and reload with Ctrl+R.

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

## Troubleshooting

- **Theme does not show up:** check that **Lucid** is enabled in Legcord's theme settings, then restart Legcord.
- **No wallpaper:** the file must be named exactly `wallpaper.png` and be in `userAssets/`.
- **Gray areas or missing effects:** Discord changes its class and variable names from time to time, so the theme may need an update.

## Using a Web Image

To use an online image instead of a local file, change the background variable:

```css
--lucid-bg-image: url(https://example.com/your-image.jpg);
```

## License

MIT, except for `wallpaper.png`: it is an example wallpaper, a screenshot from Cyberpunk 2077. The game content belongs to CD PROJEKT RED.
