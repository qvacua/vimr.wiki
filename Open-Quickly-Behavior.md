A _workspace_ is the common directory of open files of one window. The `Open Quickly` action indexes the workspace and the workspace is set as follows

* New file ➞ `~`
* Open files ➞ the common parent directory of open files (of a window)

If you have `Keep the working directory in sync with Vim's 'pwd'` option turned on, the workspace will be the containing directory of your current open file.

Note, that we do not yet handle symlinks, aliases, etc. correctly.

---

_The following is a description of the upcoming version 0.6.0:_
## Ignore Pattern
To filter out some folders or files, create `.vimr_rc` in your home folder with the following content
```
open.quickly.ignore.patterns = */.git, */.hg, .DS_Store, */target
```
Following patterns are supported
* `*/FOLDER_NAME`: If a pattern begins with `*/`, then it is treated as a folder ignore pattern, i.e. all files in the folder are ignored (the absolute path is matched against `/FOLDER_NAME`)
* `*SUFFIX`: Use this pattern when you want to ignore for example all files with certain extension
* `PREFIX*`: Use this pattern when you want to ignore all files having a prefix
* `FILENAME`: Use this pattern to ignore files whose name exactly matches it

Some examples are
* the pattern `*/.git` matches `/a/b/.git/c/d`
* the pattern `.vimr_rc` matches `/a/b/.vimr_rc`, but does _not_ match `/a/b/.vimr_rc/config`
* the pattern `.gitignore` matches `/a/b/.gitignore`
* the pattern `*.iml` matches `/a/b/c/test.iml`
* the pattern `*/.git/some` matches `/a/b/.git/somepath/branch.config`
