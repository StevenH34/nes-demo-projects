I found the [`llvm-mos` compiler](https://github.com/llvm-mos/llvm-mos-sdk) and ran the [getting started](https://github.com/llvm-mos/llvm-mos-sdk#getting-started) section.

After installing I ran this and got the obj dump:
```bash
$ mos-c64-clang -Os -o hello.prg <install_dir>/examples/hello-putchar.c

$ llvm-objdump -d hello.elf
```

I know it says not to add it to path, but I did add it to my `~/.zshrc` profile. I only ran into an issue when trying to run `llvm-objdump`, & got around it by adding `alias mos-objdump` to my profile. We'll see how this works long-term, but for now I think it's fine.

This is a really cool project that supports all kinds of 6502 platforms. I could make a game then port it to the PC Engine & Commodore.