A _workspace_ is the common directory of open files of one window. The `Open Quickly` action indexes the workspace and the workspace is set as follows

* New file ➞ `~`
* Open files ➞ the common parent directory of open files (of a window)

If you have `Keep the working directory in sync with Vim's 'pwd'` option turned on, the workspace will be the containing directory of your current open file.

Note, that we do not yet handle symlinks, aliases, etc. correctly.