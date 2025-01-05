This section is meant as a community-driven list of user workflows and ways to use television in different contexts to inspire others.

### Zed Editor File Finder

This is a drop-in file editor setup for the [zed editor](https://zed.dev/) leveraging television, a task, and keybinding.

![tv-zed-editor-compressed](https://github.com/user-attachments/assets/fc50f835-a282-438a-bbad-507320017765)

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

This should result in an interaction similar to the GIF above.
