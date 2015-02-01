[Work in Progress] _The following is a description for the upcoming version 0.7.0!_

## Menu Item Key Bindings
You can customise the menu key bindings by putting the following in `${HOME}/.vimr_rc`
```
global.keybinding.menuitem.file.new = @-a
global.keybinding.menuitem.file.open-in-tab = @-$-a
global.keybinding.menuitem.file.save-as =
# more keys described below
```
If a key is set to blank, then the menu item will have no key binding. For instance the following
```
global.keybinding.menuitem.file.save-as =
```
will set the binding of `Save As...` to empty, i.e. Command-Shift-s will be forwarded to Vim. When a key does not have an entry in `.vimr_rc`, the default binding will not be changed.

### Modifiers
* `@` for Command
* `~` for Option
* `^` for Control
* `$` for Shift

### Key Equivalent
* Any one character (to avoid weird effects, you should use only alphanumeric characters and simple symbols like `-`, i.e. avoid characters like `µ`)
* `^[` for Escape

### Syntax
Each component of the binding is separated by `-`
* `@-a` for Command a
* `^-$-a` for Control Shift a
* `@-$-1` for Command Shift 1
* `@--` for Command -
* `^[` for Escape

### Menu Item Identifiers
```
global.keybinding.menuitem.file.new
global.keybinding.menuitem.file.new-tab
global.keybinding.menuitem.file.open
global.keybinding.menuitem.file.open-in-tab
global.keybinding.menuitem.file.open-quickly
global.keybinding.menuitem.file.close
global.keybinding.menuitem.file.save
global.keybinding.menuitem.file.save-as
global.keybinding.menuitem.file.revert-to-saved
global.keybinding.menuitem.edit.undo
global.keybinding.menuitem.edit.redo
global.keybinding.menuitem.edit.cut
global.keybinding.menuitem.edit.copy
global.keybinding.menuitem.edit.paste
global.keybinding.menuitem.edit.delete
global.keybinding.menuitem.edit.select-all
global.keybinding.menuitem.view.focus-file-browser
global.keybinding.menuitem.view.focus-text-area
global.keybinding.menuitem.view.show-file-browser
global.keybinding.menuitem.view.put-file-browser-on-right
global.keybinding.menuitem.view.show-status-bar
global.keybinding.menuitem.view.font.show-fonts
global.keybinding.menuitem.view.font.bigger
global.keybinding.menuitem.view.font.smaller
global.keybinding.menuitem.view.enter-full-screen
global.keybinding.menuitem.navigate.show-folders-first
global.keybinding.menuitem.navigate.show-hidden-files
global.keybinding.menuitem.navigate.sync-vim-pwd
global.keybinding.menuitem.preview.show-preview
global.keybinding.menuitem.preview.refresh
global.keybinding.menuitem.window.minimize
global.keybinding.menuitem.window.zoom
global.keybinding.menuitem.window.select-next-tab
global.keybinding.menuitem.window.select-previous-tab
global.keybinding.menuitem.window.bring-all-to-front
global.keybinding.menuitem.help.vimr-help
```

## Select n-th Tab Key Bindings

To turn off or change the modifiers for the select n-th tab bindings, turned on to Command-[1-9] by default, you can use the following entries in `${HOME}/.vimr_rc`
```
global.keybinding.select-nth-tab.active = false
global.keybinding.select-nth-tab.modifier = @-$
```
The characters and syntax for modifiers are the same as for the custom menu item customisation (described above), however you can only customise the modifiers. The possible values for `global.keybinding.select-nth-tab.active` are `true` and `false`.