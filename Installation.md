# Requirements

vim >= v7.3.1058

# How to install

**Quick Install**

```bash
bash -c "$(curl -fsSL https://git.io/vNDOQ)"
```

**Manual install**

```bash
git clone https://github.com/tracyone/vinux ~/.vim
```

Then start vim.

**MS Windows installation**

Install [git-for-window](https://git-scm.com/download/win), then

```bash
git clone https://github.com/tracyone/vinux /c/Users/yourname/vimfiles
```

Notice: **yourname** is your login name in your windows OS.

# How to update

Ensure you have git installed, start vim, then press `Space ud`, it will update vinux to **lastest release**.

If you like to use the lastest version of vinux, you can cd to the `~/.vim` or `/c/Users/yourname/vimfiles`

```
git checkout master
git pull origin master
```

# Try vinux without breaking your config

Please see [Load vinux from nonstandard directory](https://github.com/tracyone/vinux/wiki/Load-vinux-from-nonstandard-directory).

# How to uninstall

Just delete the whole directory: `~/.vim` OR `/c/Users/yourname/vimfiles` in windows.