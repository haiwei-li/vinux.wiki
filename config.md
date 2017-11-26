
<!-- vim-markdown-toc GFM -->
* [feature config](#feature-config)
    * [Dynamic enable & disable feature](#dynamic-enable--disable-feature)
    * [Writing feature](#writing-feature)
    * [Tools feature](#tools-feature)
    * [Frontend feature](#frontend-feature)
    * [Complete feature](#complete-feature)
    * [Airline feature](#airline-feature)
    * [Plugins auto install feature](#plugins-auto-install-feature)
    * [Fun feature](#fun-feature)
    * [Edit feature](#edit-feature)
    * [Language C feature](#language-c-feature)
    * [Jump feature](#jump-feature)

<!-- vim-markdown-toc -->

# feature config

After installed t-vim, you will find `feature.vim` in `~/.vim/`.

Open feature.vim, following features can be configed:

```vim
let g:feat_enable_writing=1
let g:feat_enable_tools=1
let g:feat_enable_frontend=0
let g:feat_enable_complete=1
let g:feat_enable_airline=0
let g:enable_auto_plugin_install=1
let g:feat_enable_fun=1
let g:feat_enable_edit=1
let g:complete_plugin_type='ycm'
let g:feat_enable_c=1
let g:feat_enable_jump=1
let g:feat_enable_basic=1
let g:feat_enable_vim=1
let g:feat_enable_gui=1
let g:feat_enable_tmux=1
let g:airline_powerline_fonts=1
let g:feat_enable_help=1
let g:feat_enable_markdown=0
let g:feat_enable_git=1
```

## Dynamic enable & disable feature

Keymap:

`<SPC>fe`: dynamic enable feature.

`<SPC>fd`: dynamic disable feature.

## Writing feature

To enable this feature, just edit `feature.vim` and change following line:

```vim
let g:feat_enable_writing=1
```

After enable this feature, you can:

1. You can focus your writing using [junegunn/goyo.vim](https://github.com/junegunn/goyo.vim)
2. You can edit org file and manager your todo list

## Tools feature

To enable this feature, just edit `feature.vim` and change following line:

```vim
let g:feat_enable_tools=1
```

1. [crunch.vim](https://github.com/arecarn/vim-crunch).A Calculator.
2. [vim-youdao-translater](https://github.com/ianva/vim-youdao-translater).
3. [DrawIt](https://github.com/vim-scripts/DrawIt)
4. [VimExplorer](https://github.com/mbbill/VimExplorer)
5. [renamer.vim](https://github.com/qpkorr/vim-renamer)
6. [vinarise.vim](https://github.com/Shougo/vinarise.vim)
7. [vim-gtfo](https://github.com/justinmk/vim-gtfo)
8. [fencview](https://github.com/mbbill/fencview)
9. [dictionary.vim](https://github.com/itchyny/dictionary.vim)

## Frontend feature

To enable this feature, just edit `feature.vim` and change following line:

```vim
let g:feat_enable_frontend=1
```

1. [mattn/emmet-vim](https://github.com/mattn/emmet-vim)
2. [hail2u/vim-css3-syntax](https://github.com/hail2u/vim-css3-syntax)
3. [cakebaker/scss-syntax.vim](https://github.com/cakebaker/scss-syntax.vim)
4. [othree/html5.vim](https://github.com/othree/html5.vim)
5. [moll/vim-node](https://github.com/moll/vim-node)
6. [maksimr/vim-jsbeautify](https://github.com/maksimr/vim-jsbeautify)
7. [tmhedberg/SimpylFold](https://github.com/tmhedberg/SimpylFold)


## Complete feature

## Airline feature

![screenshot for airlien](https://user-images.githubusercontent.com/4246425/28780844-c84380a2-763a-11e7-9044-64d7b5e99e5b.png)

To enable this feature, just edit `feature.vim` and change following line:

```vim
let g:feat_enable_airline =1

```

To enable power line font:

```vim
let g:airline_powerline_fonts=1
```

Of course you need to install power line font:[YaHei-Consolas-Hybrid-For-Powerline](https://github.com/Magnetic2014/YaHei-Consolas-Hybrid-For-Powerline)


## Plugins auto install feature

## Fun feature

## Edit feature

## Language C feature

## Jump feature