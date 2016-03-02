[[images/12.png]]

### Overview

The "Stashes" view lets you manipulate the stashes in the Git repository. You can browse the saved stashes and see their diffs, apply and delete (aka "drop") stashes or save new ones.

Like when using the Git command line interface, if you attempt to apply a stash which would result in conflicts in the index or working directory, the operation is aborted and the working directory is left untouched.

### Keyboard Shortcuts

- <kbd>Arrow up</kbd> & <kbd>Arrow down</kbd> to select a different stash
- <kbd>Return</kbd> to apply the selected stash
- <kbd>Delete</kbd> to delete the selected stash
- `S` to save a new stash

### Tips

- You can undo saving a stash with <kbd>Cmd-Z</kbd> or from the "Edit" menu
- If you delete a stash by mistake, you can undo the deletion with <kbd>Cmd-Z</kbd> or from the "Edit" menu
- You can also double-click on a stash to apply it
- If you want to "pop" a stash à la `git stash pop`, since this is not a built-in action, you need to apply the stash first then delete it
- You can resize the panes by putting your mouse over a divider and dragging
- You can copy the name of the selected stash with <kbd>Cmd-C</kbd>

### Known Issues and Limitations

- As it affects the working directory and index, using undo / redo after saving a stash cannot be guaranteed to work in all cases

### More Information

- See [this topic](https://github.com/git-up/GitUp/wiki/Viewing-Diffs-in-GitUp) to learn more about the diff area