[YouCompleteMe](https://github.com/Valloric/YouCompleteMe) is awesome, but it is too difficult to install.

By default, vinux will not build YouCompleteMe, You must build it yourself.

In macOS:

```bash
cd ~/.vim/bundle/YouCompleteMe
./install.py --system-libclang --clang-completer
```

In arm64 linux distribution:

```bash
cd ~/.vim/bundle/YouCompleteMe
./install.py --clang-completer
```

In MS Windows:

No need to install, vinux use `snakeleon/YouCompleteMe-x86` and `snakeleon/YouCompleteMe-x64` pre build binary.


Official installation tutorial please see : [YouCompleteMe#installation](https://github.com/Valloric/YouCompleteMe#installation)
