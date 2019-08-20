**Plugin:**

[lambdalisue/vim-manpager](https://github.com/lambdalisue/vim-manpager)

**vim function:**

```vim
function! te#utils#find_mannel() abort
    let l:man_cmd=':Man'
    if !exists(l:man_cmd)
        call te#utils#EchoWarning('You must install lambdalisue/vim-manpager first!')
        return -1
    endif
    let l:cur_word=expand('<cword>')
    let l:ret = te#utils#GetError(l:man_cmd.' 3 '.l:cur_word,'\cno \(manual\|entry\).*')
    "make sure index valid
    if l:ret != 0
        let l:ret = te#utils#GetError(l:man_cmd.' 2 '.l:cur_word,'\cno \(manual\|entry\).*')
        if l:ret != 0
            execute 'silent! help '.l:cur_word
        endif
    endif
endfunction
```

**keymapping:**

```vim
nnoremap <buffer> <silent> K :call te#utils#find_mannel()<cr>
```

**shell config:**

```bash
export MANPAGER="vim -c MANPAGER -"
```


