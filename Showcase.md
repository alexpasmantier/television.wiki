This section is meant as a community-driven list of user workflows and ways to use television in different contexts to inspire others.

## Dynamically Update Theme (light/dark mode)

Television has both UI and syntax themes that need to be updated. One way to update those themes via scripting is to reference an "adaptive" theme in the television config and change the symlink to those theme files.

`~/.config/television/config.toml`

```toml
[ui]
theme = "adaptive"

[previewers.file]
theme = "adaptive"
```

Add a script that can change the adaptive themes to dark themes...

```sh
ln -s -f ~/.config/bat/themes/CatppuccinMocha.tmTheme ~/.config/bat/themes/adaptive.tmTheme;
ln -s -f ~/.config/television/themes/catppuccin-mocha.toml ~/.config/television/themes/adaptive.toml;
bat cache --build
```

...and the light would just do the opposite...

```sh
ln -s -f ~/.config/bat/themes/CatppuccinMocha.tmTheme ~/.config/bat/themes/adaptive.tmTheme;
ln -s -f ~/.config/television/themes/catppuccin-mocha.toml ~/.config/television/themes/adaptive.toml;
bat cache --build
```

In the video below I've got a script named `toggle_theme` that, among other things, updates these symlinks and changes my terminal's (Wezterm) theme. I typically kick this script off from within an editor so I don't see that logging.

https://github.com/user-attachments/assets/c884b329-05cb-4749-a264-65235fa7e0b9


## Zed Editor File Finder

This is a drop-in file editor setup for the [zed editor](https://zed.dev/) leveraging television, a task, and keybinding.

1. Install television
2. Add a task for a file finder

`tasks.json`
```jsonc
{
  "label": "File Finder",
  "command": "zed \"$(tv files)\"",
  "hide": "always",
  "allow_concurrent_runs": true,
  "use_new_terminal": true
},
```

3. Add keybinding to open file finder in center terminal

`keymap.json`
```jsonc
// replace file_finder::Toggle
"cmd-p": [
  "task::Spawn",
  { "task_name": "File Finder", "reveal_target": "center" }
],
```

This should result in an interaction similar to...

https://github.com/user-attachments/assets/d05e5bc4-f020-4338-aa6e-a3832c95ad32

