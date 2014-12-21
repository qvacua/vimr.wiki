VimR comes with a command-line tool `vimr`.
```
$ vimr file1 file2 ...       # opens file1, file2, ... in tabs in the front most window.
$ vimr -n file1 file2 ...    # opens file1, file2, ... in tabs in a new window.
$ vimr -m file1 file2 ...    # opens file1, file2, ... in separate new windows
$ vimr -l 10 file1           # go to line 10 of file1 (file1 is either opened or brought to front)
$ vimr -h                    # show help
```
It can be installed via Preferences ➝ General ➝ "Copy 'vimr' CLI Tool..." button as shown below  
![](https://github.com/qvacua/vimr/blob/master/Meta/wiki/Preferences-General.png)  
Save the tool in your `PATH`.

The communication between the script and VimR is done via AppleScript. If you want to use AppleScript for above tasks, open the dictionary of VimR with Script Editor.