VimR does not come with a command line tool (as macvim does, for example) but the OS X `open` command can be used to get basic support:

```
$ alias v="open -a VimR"
```

(The -a flag requires that VimR be installed in /Applications or ~/Applications)

This may not support all features of a vim or macvim command line, but it opens files and directories as you would expect.

---

_NOTE: The following is valid only for versions greater than `0.4.1-SNAPSHOT-20141216-2123`, which can be downloaded [here](http://taewon.de/snapshots/?C=M;O=D)._

VimR does come with a command-line tool `vimr`.
```
$ vimr file1 file2 ...       # opens file1, file2, ... in tabs in the front most window.
$ vimr -n file1 file2 ...    # opens file1, file2, ... in tabs in a new window.
$ vimr -m file1 file2 ...    # opens file1, file2, ... in separate new windows
$ vimr -l 10 file1           # go to line 10 of file (file1 is either opened or brought to front)
$ vimr -h                    # show help
```
It can be installed via Preferences ➝ General ➝ "Copy 'vimr' CLI Tool..." button as shown below  
![](https://github.com/qvacua/vimr/blob/script/Meta/wiki/Preferences-General.png)  
Save the tool in your `PATH`.

The communication between the script and VimR is done via AppleScript. If you want to use AppleScript for above tasks, open the dictionary of VimR with Script Editor.