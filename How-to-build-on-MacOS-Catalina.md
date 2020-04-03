# Building on OSX Catalina with Clang

## Prerequisites

- Install XCode and Developer Tools.

## Building

- `which brew || /usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"`
- `brew install --force cmake boost llvm openssl`
- `export CC=/usr/local/opt/llvm/bin/clang`
- `export CXX=/usr/local/opt/llvm/bin/clang++`
- `git clone -b master --single-branch https://github.com/mangocoinproject/mangocoin`
- `cd mangocoin`
- `mkdir build`
- `cd build`
- `cmake ..`
- `make`

If you get this error:
```
make[2]: *** No rule to make target `/usr/local/opt/llvm/lib/libc++fs.a', needed by `src/ftswallet'.  Stop.
make[1]: *** [src/CMakeFiles/zedwallet.dir/all] Error 2
make: *** [all] Error 2
```

Open up your text editor and replace all instances of this `/usr/local/opt/llvm/lib/libc++fs.a` with this `/usr/local/opt/llvm@8/lib/libc++fs.a`

And then rerun make `make` 

The binaries will be in the `src` folder when you are complete.

- `cd src`
- `./Mangocoind --version`