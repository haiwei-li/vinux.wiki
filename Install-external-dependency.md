# Ubuntu

```bash
sudo apt-get install cscope exuberant-ctags curl git 
```

# Mac

Install [homebrew](https://brew.sh) first.

```bash
brew install curl git cscope ctags
```

# Windows

dowload *.exe then copy them to c:\Windows\system32

[curl x86_64](https://curl.haxx.se/download.html#Win64)

[curl x86](https://curl.haxx.se/download.html#Win32)

[ctags](http://prdownloads.sourceforge.net/ctags/ctags58.zip)

[cscope](https://sourceforge.net/projects/cscope/files/)

[git](https://git-scm.com/downloads)


# the_silver_searcher

[the_silver_searcher#installing](https://github.com/ggreer/the_silver_searcher#installing)

# clang

[Clang download page](http://releases.llvm.org/download.html)


# Install neovim

[Installing-Neovim](https://github.com/neovim/neovim/wiki/Installing-Neovim)

# Install vim8

[vim-win32-installer](https://github.com/vim/vim-win32-installer/releases)


Build vim8 from source:


```bash
git clone https://github.com/vim/vim

cd vim

./configure \
--with-features=huge \
--with-compiledby="$(whoami)" \
--enable-multibyte \
--enable-gui=auto \
--enable-python2interp \
--enable-gpm \
--enable-cscope \
--enable-fontset \
--enable-termtruecolor \
--enable-fail-if-missing

make && sudo make install

```