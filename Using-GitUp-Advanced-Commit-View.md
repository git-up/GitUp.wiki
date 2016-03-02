[[images/14.png]]

### Overview

The "Advanced Commit" view is intended for experienced Git users as it lets control precisely how commits are prepared and created through the repository index (aka "staging area") and working directory.

If you want a simpler commit interface, consider using the "[Simple Commit](https://github.com/git-up/GitUp/wiki/Using-GitUp-Simple-Commit-View)" view instead.

*You can toggle between the "Simple" and "Advanced" commit modes from the GitUp preferences accessible from the "GitUp" menu.*

### Mouse Interface

- To select lines to stage or unstage, click in the line numbers margin of the diff area (you can also extend the line selection by pressing <kbd>Shift</kbd> and <kbd>Cmd</kbd> as in standard Mac apps)
- You can select multiple files in the "Working Directory" and "Index" file lists using <kbd>Shift</kbd> and <kbd>Cmd</kbd> (same as in standard Mac apps)
- Stage or stage files by dragging them between the "Working Directory" and "Index" file lists
- You can also double-click on files to stage or unstage them

### Keyboard Shortcuts

- <kbd>Tab</kbd> to switch between the "Working Directory" file list, "Index" file list and commit message form
- <kbd>Arrow up</kbd> & <kbd>Arrow down</kbd> to select a different file (combine with <kbd>Shift</kbd> to select multiple files)
- <kbd>Return</kbd> to stage or unstage the selected file(s) or line(s)
- <kbd>Delete</kbd> to discard changes from the selected file(s) or line(s) (working Directory only)
- <kbd>U</kbd> to unstage all files from the "Index" file list
- <kbd>S</kbd> to stage all files in the "Working Directory" file list
- <kbd>Opt-D</kbd> to discard changes from all files in the "Working Directory" file list
- <kbd>O</kbd> to open the selected file(s) with their default external editors
- <kbd>D</kbd> to view the diffs for the selected file(s) with the external diff tool
- <kbd>R</kbd> to resolve the merge conflicts for the selected file(s) with the external merge diff tool
- <kbd>M</kbd> to mark the selected file(s) with merge conflicts as resolved
- <kbd>A</kbd> to enable / disable amending HEAD
- <kbd>Return</kbd> to insert a newline in the commit message form
- <kbd>Opt-Return</kbd> to perform the commit

### Tips

- If you did commit by mistake, you can undo the commit with <kbd>Cmd-Z</kbd> or from the "Edit" menu
- If you discard all changes in a file, it will actually be moved to the Trash where you can still retrieve later if needed
- You can view the diff for a specific file with the external diff tool using the action menu (gear icon)
- You can resize the panes by putting your mouse over a divider and dragging
- You can copy the names of the selected files with <kbd>Cmd-C</kbd>

### More Information

- See [this topic](https://github.com/git-up/GitUp/wiki/Viewing-Diffs-in-GitUp) to learn more about the diff area
- See [this topic](https://github.com/git-up/GitUp/wiki/Handling-Merge-Conflicts-in-GitUp) for handling merge conflicts