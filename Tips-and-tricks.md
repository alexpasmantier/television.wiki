## Useful aliases
### Git
cd into a git repository on your system
```bash
cd `tv git-repos`
```

checkout a branch (using the `git-branch` cable channel)
```bash
git checkout `tv git-branch`
```

### Opening files
opening any file in your default editor
```bash
tv | xargs -I {} open {}
```
using vscode
```bash
code --goto `tv`
```
using vim
```bash
vim `tv`
```