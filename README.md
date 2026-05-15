# ghostty-config

Mi configuración de [Ghostty](https://ghostty.org/) sobre Omarchy Linux (Arch + Hyprland).

Snapshot tomado el 2026-05-15. Tema actual: **Everforest** (vía Omarchy).

## Qué hay acá

```
config           # ~/.config/ghostty/config (literal)
theme.conf       # snapshot del tema activo (Everforest) — colores y palette
shaders/         # custom shaders (cursor trail + alternativas)
```

## Setup actual

- **Font**: JetBrainsMono Nerd Font, Regular, 15pt
- **Window**: padding 14/14, `confirm-close-surface=false`, `resize-overlay=never`
- **Cursor**: bloque sólido, sin blink
- **Custom shader activo**: `shaders/cursor_blaze.glsl` (cursor trail con bloom)
- **Keybinds custom**:
  - `super+v` / `super+c` — paste / copy (alternativa a `shift+insert` / `ctrl+insert`)
  - `super+ctrl+shift+alt+arrows` — resize splits

## Theme (Everforest)

Colores activos (ver `theme.conf` para palette completa):
- Background `#2d353b` · Foreground `#d3c6aa`
- Reds `#e67e80` · Greens `#a7c080` · Yellows `#dbbc7f`
- Blues `#7fbbb3` · Magentas `#d699b6` · Cyans `#83c092`

## Cómo lo uso

El `config` referencia el tema vía la integración de Omarchy:
```
config-file = ?"~/.config/omarchy/current/theme/ghostty.conf"
```
El `?` hace el include opcional — si el path no existe, no rompe.

Cuando se cambia el tema con `omarchy theme set <name>`, el symlink se actualiza y Ghostty toma el nuevo tema en el próximo reload.

## Cómo usarlo si no tenés Omarchy

1. Copiá `config` a `~/.config/ghostty/config`
2. Reemplazá la línea del `config-file` por:
   ```
   config-file = theme.conf
   ```
   y copiá `theme.conf` al lado del `config`.
3. Copiá la carpeta `shaders/` a `~/.config/ghostty/shaders/` (o ajustá el path absoluto en `config`).
4. Asegurate de tener `JetBrainsMono Nerd Font` instalada.

## Shaders incluidos

- `cursor_blaze.glsl` — cursor trail (activo)
- `bloom.glsl` — glow sobre highlights
- `bettercrt.glsl` — scanlines + curvatura leve
- `animated-gradient-shader.glsl` — gradiente vivo de fondo

Para cambiar: editar `custom-shader` en `config`.
