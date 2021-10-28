vinux has following dependency:

1. cscope. A developer's tool for browsing source code.
2. ctags. Generates an index (or tag) file of C language objects found in C source and header files.
3. curl. 
4. git.
5. ag. A code searching tool similar to ack, which a focus on speed.
6. clang. ycm, vim-clang-format, clang_complete and deoplete.nvim dependence on clang binary or clang lib.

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

[git](https://github.com/git-for-windows/git/releases)

[windows relate tools are collected here](https://github.com/tracyone/vim_mswin_package)

# the_silver_searcher

[the_silver_searcher#installing](https://github.com/ggreer/the_silver_searcher#installing)


# clang

[Clang download page](http://releases.llvm.org/download.html)


# Install neovim

[Installing-Neovim](https://github.com/neovim/neovim/wiki/Installing-Neovim)

# Install vim8

- [vim-win32-installer](https://github.com/vim/vim-win32-installer/releases)
- [vim package for MS windows](https://github.com/tracyone/vim_mswin_package)


Build vim8 from source:


```bash
git clone https://github.com/vim/vim

cd vim

./configure \
--with-features=huge \
--with-compiledby="$(whoami)" \
--enable-multibyte \
--enable-gui=auto \
--enable-pythoninterp \
--enable-gpm \
--enable-cscope \
--enable-fontset \
--enable--terminal \
--enable-termtruecolor \
--enable-fail-if-missing

make && sudo make install

```

On macOS, you can install vim8 by homebrew.

```bash
brew install vim
```