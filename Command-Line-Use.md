VimR does not come with a command-line tool (as macvim does, for example) but the OS X `open` command can be used to get basic support:

```
$ alias v="open -a VimR"
```

(The -a flag requires that VimR be installed in /Applications or ~/Applications)

This may not support all features of a vim or macvim command line, but it opens files and directories as you would expect.