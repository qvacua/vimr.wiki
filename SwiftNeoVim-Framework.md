## About

_SwiftNeoVim_ is a Cocoa framework which wraps NeoVim with its `runtime`-files. It provides `NeoVimView` which you can use as any other `NSView` subclass. It's used in its parent project VimR.

## How To Use

Look at the `MacNeovim` target: it's a very simple app which using the `NeoVimView`. Basically you have to do the following:

1. Build the `SwiftNeoVim` framework target in the VimR project.
2. Embed the resulting `SwiftNeoVim.framework` in your project as any other 3rd party frameworks you use.
3. Create an instance of `NeoVimView` where you want to have NeoVim.
4. Optionally, but most probably you want to do this, implement the `NeoVimViewDelegate` protocol.
