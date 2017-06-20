These are some miscellaneous notes I've collected that could be helpful. Some of them explain weird configure command choices.

# Directory assumptions
The build directory and source code can be most anywhere. On my system, I did all of the work in a directory tree under `$HOME/.local/src/cross` with subdirectories like `src` and `build` to control the chaos. That meant I did most builds from `$HOME/.local/src/cross/build/pkgname` and called configure scripts as `../../src/pkgname-version/configure`.

The target directory where the cross compiler(s) will be installed can be most anywhere. On my system, this was `$HOME/.local/share/cross`. There is no reason why they couldn't be installed in a system-wide directory, but that requires root access.

# Add the `bin` directory to your path!
*Don't forget to add the `bin` directory to your path!* You can run this in the current shell to use it for the current session, or add it to a file like `.bashrc` to save the change and always have these toolchains available.
```
export PATH="$HOME/.local/share/cross/bin:$PATH"
```

# Why the extra LDFLAGS?
It's possible for the toolchains to fail to build with strange errors about not being able to find a working C compiler, which, when investigated, comes down to not finding a library you're sure you've built and installed and is right there in the install directory. In order to avoid this, absolutely everything for the host system is built with a linker flag to check the install directory first.

When building libraries, this is appended to configure arguments:
```
LDFLAGS="-Wl,-rpath=$HOME/.local/share/cross/lib"
```

Building GCC toolchains works a little differently, so this is appended:
```
--with-{stage1,boot}-ldflags="-Wl,-rpath=$HOME/.local/share/cross/lib"
```
