# How to install

**Quick Install**

> sh -c "$(curl -fsSL https://raw.githubusercontent.com/tracyone/t-vim/master/install.sh)"

**Manual install**

> git clone https://github.com/tracyone/t-vim ~/.vim

Then start vim.

**MS Windows installation**

Install [git-for-window](https://git-scm.com/download/win), then

> git clone https://github.com/tracyone/t-vim /c/Users/yourname/vimfiles

Notice: **yourname** is your login name in your windows OS.

# How to update

There are several way to update t-vim:

1. Start vim, then press `Space+ud`, it will update t-vim to lastest release.
2. cd to to `~/.vim`, execute `./install.sh`, it will update t-vim to lastest release.
3. cd to to `~/.vim`, execute `git pull origin master`

# How to uninstall

Just delete the whole `~/.vim` and `/c/Users/yourname/vimfiles`
