You need to have the `patch` binary in your PATH in order to use this project.

```
$ /usr/local/bin/patch --version
GNU patch 2.7.6
Copyright (C) 2003, 2009-2012 Free Software Foundation, Inc.
Copyright (C) 1988 Larry Wall

License GPLv3+: GNU GPL version 3 or later <http://gnu.org/licenses/gpl.html>.
This is free software: you are free to change and redistribute it.
There is NO WARRANTY, to the extent permitted by law.

Written by Larry Wall and Paul Eggert
```

**Please note**: This will not work with the `patch` binary that is shipped with macOS.
```
$ patch --version
patch 2.0-12u11-Apple
```
But you can install `GNU patch` like so:
```
brew install gpatch;
brew link gpatch --force --overwrite;
# restart your terminal, e.g. by closing it and opening a new instance or running something like "source ~/.zshrc"
```