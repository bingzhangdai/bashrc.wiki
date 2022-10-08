# Prerequisite
BASH 版本大于等于4，最好大于等于5。
 
### mac
Mac 需要安装`coreutils, grep`并且更新`PATH`。
```bash
brew install coreutils grep
PATH="$(brew --prefix coreutils)/libexec/gnubin:$PATH"
PATH="$(brew --prefix grep)/libexec/gnubin:$PATH"
```

## Required


## Nice to have

* [fzf](https://github.com/junegunn/fzf)
* [fd](https://github.com/sharkdp/fd)
