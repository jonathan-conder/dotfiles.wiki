# Installation

```console
$ gitdir="${HOME}/.local/state/dotgit"
$ repo='git@github.com:jonathan-conder/dotfiles.git'

$ git clone --bare "${repo}" "${gitdir}"
$ git --git-dir="${gitdir}" --work-tree="$HOME" checkout  # remove existing files if prompted

$ chmod go-rwx ~/.local/share/gnupg
```
