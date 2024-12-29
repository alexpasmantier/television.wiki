Television can integrate with your shell to provide smart autocompletion based on the commands you start typing.


https://github.com/user-attachments/assets/9cfa53e8-8015-457f-8d8d-f223e42e20a6

## Enabling shell integration
### Zsh
To enable shell integration for zsh, run:
```bash
echo 'eval "$(tv init zsh)"' >> ~/.zshrc
```
And then restart your shell or run:
```bash
source ~/.zshrc
```

Hitting <kbd>Ctrl-T</kbd> in your shell will now open `tv` for autocompletion.

*Support for other shells is coming soon.*

## Configuring autocompletion
Shell integration works by setting a dedicated shell keybinding that launches tv with the current prompt buffer so that tv may guess which channel (builtin or cable) is the most appropriate.

Which channel gets effectively chosen for different commands can be tweaked in the `shell_integration` section of the configuration file:
```toml
[shell_integration.commands]
"ls" = "dirs"
"cat" = "files"
```
Each key is a command that will trigger tv with the corresponding channel as value.

Example: say you want the following prompts to trigger the following channels when pressing <CTRL-T>:
- `git checkout` should trigger the `git-branches` channel
- `ls` should trigger the `dirs` channel
- `cat` should trigger the `files` channel

You would add the following to your configuration file:
```toml
[shell_integration.commands]
"git checkout" = "git-branches"
"ls" = "dirs"
"cat" = "files"
```

The default configuration is as follows:

```toml
[shell_integration.commands]

# shell history (according to your shell)
"" = "zsh-history"

# environment variables
"export" = "env"
"unset" = "env"

# dirs channel
"cd" = "dirs"
"ls" = "dirs"
"rmdir" = "dirs"

# files channel
"cat" = "files"
"less" = "files"
"head" = "files"
"tail" = "files"
"vim" = "files"
"bat" = "files"

# git-branch channel
"git checkout" = "git-branch"
"git branch -d" = "git-branch"

# docker-images channel
"docker run" = "docker-images"

# gitrepos channel
"nvim" = "git-repos"
```

### Automatically executing selection
The shell integration scripts can be obtained (and modified) by running:
```shell
tv init zsh
```

Uncommenting `zle accept-line` below will automatically execute the command when accepting a suggestion:
```zsh
_tv_search() {
    emulate -L zsh
    zle -I

    local current_prompt
    current_prompt=$LBUFFER

    local output

    output=$(tv --autocomplete-prompt "$current_prompt" $*)

    zle reset-prompt

    if [[ -n $output ]]; then
        RBUFFER=""
        LBUFFER=$current_prompt$output

        # uncomment this to automatically accept the line
        # (i.e. run the command without having to press enter twice)
        # zle accept-line
    fi
}


zle -N tv-search _tv_search


bindkey '^T' tv-search
```

