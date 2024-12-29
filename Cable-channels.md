> _Tired of broadcast television? Want to watch your favorite shows on demand? television has you covered with cable channels. Cable channels are channels that are not built-in to television but are instead provided by the community._

Installing cable channels is as simple as creating provider files in your configuration folder.

A provider file is a `*channels.toml` file that contains cable channel prototypes defined as follows:

**my-custom-channels.toml**
```toml
[[cable_channel]]
name = "git-log"
source_command = 'git log --oneline --date=short --pretty="format:%h %s %an %cd" "$@"'
preview_command = 'git show -p --stat --pretty=fuller --color=always {0}'

[[cable_channel]]
name = "dotfiles"
source_command = 'fd -t f . $HOME/.config'
preview_command = ':files:'
```

This would add two new cable channels to `television`:
- a `git-log` channel, using the specified `source_command` to get its entries and using the `preview_command` to generate previews
- a `dotfiles` channel, using the specified `source_command` to get its entries and using tv's builtin `files` previewer

These cable channels are accessible:
- through the cli `tv my-dotfiles` or `tv git-log`
- using the remote control mode as shown below

![cable channels](https://github.com/alexpasmantier/television/blob/main/assets/cable_channels.png "Cable channels")

## Cable channel prototypes spec
```[[cable_channel]]
name = String
source_command = String
preview_command = Option<String>
preview_delimiter = Option<String>
```
> [!TIP]
> **`preview_command` may be:**
> * a shell command that produces an output given the selected entry (or a segment of it)
> * a reference to a builtin previewer formatted as `:previewer:` where `previewer` is one of the following:
>   * `files` (syntax highlighted content)
>   * `env` (environment variable values)
>   * `basic` (the full entry string)

> [!TIP] 
> **Deciding which part of the source command output to pass to the previewer:**
> 
> By default, each line of the source command can be passed to the previewer using `{}`. 
> 
> If you wish to pass only a part of the output to the previewer, you may do so by specifying the `preview_delimiter` to use as a separator and refering to the desired part using the corresponding index.
> 
> **Example:**
> ```toml
> [[cable_channel]]
> name = "Disney channel"
> source_command = 'echo "one:two:three:four" && echo "five:six:seven:eight"'
> preview_command = 'echo {2}'
> preview_delimiter = ':'
> # which will pass "three" and "seven" to the preview command
> ```

# General purpose
## Git
<details>
  <summary>
    logs
  </summary>

```toml
[[cable_channel]]
name = "git-log"
source_command = 'git log --oneline --date=short --pretty="format:%h %s %an %cd" "$@"'
preview_command = 'git show -p --stat --pretty=fuller --color=always {0}'
```
<img width="2556" alt="Screenshot 2024-12-07 at 13 16 24" src="https://github.com/user-attachments/assets/a2244026-46dc-477c-9afc-552556f76194">

</details>

<details>
    <summary> branches </summary>

```toml
[[cable_channel]]
name = "git-branch"
source_command = 'git --no-pager branch --all --format="%(refname:short)"'
preview_command = 'git show -p --stat --pretty=fuller --color=always {0}'
```

<img width="2556" alt="Screenshot 2024-12-07 at 13 40 13" src="https://github.com/user-attachments/assets/74890599-c6b4-4ee9-91e2-cd60864e6c5e">

</details>

<details>
    <summary> files </summary>

```toml
[[cable_channel]]
name = "git-files"
source_command = 'git ls-files'
preview_command = 'bat -n --color=always {}'
```

</details>

<details>
    <summary> reflog </summary>

```toml
[[cable_channel]]
name = "git-reflog"
source_command = 'git reflog'
preview_command = 'git show -p --stat --pretty=fuller --color=always {0}'
```

</details>

## Docker

<details>
    <summary> images </summary>

```toml
[[cable_channel]]
name = "docker-images"
source_command = 'docker image list --format "{{.ID}} {{.Repository}}\t{{.Tag}}\t{{.Size}}"'
preview_command = 'docker image inspect {0} | jq -C'
```

</details>

## S3

<details>
    <summary> buckets </summary>

```toml
[[cable_channel]]
name = "s3-buckets"
source_command = 'aws s3 ls | cut -d " " -f 3'
preview_command = 'aws s3 ls s3://{0}'
```

</details>

# MacOS-specific
## Homebrew
<details>
<summary> brew list </summary>

```toml
[[cable_channel]]
name = "Brew list"
source_command = 'brew list --versions'
preview_command = 'brew info {0}'
```
<img width="2557" alt="Screenshot 2024-12-07 at 14 20 25" src="https://github.com/user-attachments/assets/2e55ddb9-c77e-4e1a-b322-03861497db9a">

</details>

# Linux-specific
🚧 In construction 🚧 

# Windows-specific
🚧 In construction 🚧 