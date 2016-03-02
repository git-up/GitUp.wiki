[[images/11.png]] 

### Overview

One of GitUp's most powerful features, but still very intuitive, is commit splitting. Simply explained, it lets you take any commit and takes some of its changes (either entire files or just some lines) and "move" them from the "old" commit into a "new" commit.

Note that it's not possible to discard changes or add new ones. You can only move changes between the old and new commits.

### Rewriting in Action

Commit splitting does not modify your repository or working directory in any way until you finish. Just move the changes between the old and new commits and use the diff area to validate what each commit looks like.

When you are done, just click "Continue..." and provide commit messages for both commits, before finally confirming the split.

### Mouse Interface

- You can select multiple files in the "Old Commit" and "New Commit" file lists using <kbd>Shift</kbd> and <kbd>Cmd</kbd> (same as in standard Mac apps)
- Move files by dragging them between the "Old Commit" and "New Commit" file lists
- You can also double-click on files to move them

### Keyboard Shortcuts

- While in the splitting view:
 - <kbd>Tab</kbd> to switch between "Old Commit" and "New Commit" file lists
 - <kbd>Arrow up</kbd> & <kbd>Arrow down</kbd> to select a different file (combine with <kbd>Shift</kbd> to select multiple files)
 - <kbd>Return</kbd> to move the selected file(s) while in the "Old Commit" or "New Commit" file lists
 - <kbd>Return</kbd> to move the selected lines in the diff area
 - <kbd>D</kbd> to view the diffs for the selected file(s) with the external diff tool
 - <kbd>Opt-Return</kbd> to continue and enter the message view
- While in the message view:
 - <kbd>Tab</kbd> to switch between the 2 message fields
 - <kbd>Return</kbd> to insert a newline in the commit message
 - <kbd>Opt-Return</kbd> to perform the commit
 - <kbd>Esc</kbd> to return to the splitting view

### Tips

- If you botched your commit splitting, just undo with <kbd>Cmd-Z</kbd> or from the "Edit" menu
- You can view the diff for a specific file with the external diff tool using the action menu (gear icon)
- You can resize the panes by putting your mouse over a divider and dragging

### More Information

- See [this topic](https://github.com/git-up/GitUp/wiki/Viewing-Diffs-in-GitUp) to learn more about the diff area