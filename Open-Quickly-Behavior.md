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
Each pattern is treated as a shell wildcard pattern. If you want to ignore a whole folder like `.git`, begin the pattern with `*/`, then VimR will treat the pattern as a folder pattern and will ignore the whole folder. If a pattern does not start with `*/`, then only the name will be matched. Thus:

* the pattern `*/.git` matches `/a/b/.git/c/d`
* the pattern `.git` matches `/a/b/.git`, but does _not_ match `/a/b/.git/config`
* the pattern `.gitignore` matches `/a/b/.gitignore`
* the pattern `*.iml` matches `/a/b/c/test.iml`
* the pattern `*/.git/*.config` matches `/a/b/.git/branch.config`

