[[images/15.png]]

### Overview

The "Simple Commit" view is intended for Git newcomers as it abstracts the repository index (aka "staging area") so users don't have to deal with it. Basically you can only:

- View the list of all changed files in the repository (to advanced Git users, this means unifying the index and working directory changes)
- Discard all changes in one or more files
- Create a new commit encompassing all the changed files

If you need to do anything more advanced like manipulating the index changes separately from the working directory ones, committing only some files or some lines, or simply want to mirror how the Git command line interface works, you will want to use the "[Advanced Commit](https://github.com/git-up/GitUp/wiki/Using-GitUp-Advanced-Commit-View)" view instead.

*You can toggle between the "Simple" and "Advanced" commit modes from the GitUp preferences accessible from the "GitUp" menu.*

### Keyboard Shortcuts

- <kbd>Arrow up</kbd> & <kbd>Arrow down</kbd> to jump to a different file
- <kbd>O</kbd> to open the selected file with its default external editor
- <kbd>D</kbd> to view the diffs for the selected file(s) with the external diff tool
- <kbd>R</kbd> to resolve the merge conflicts for the selected files with the external merge diff tool
- <kbd>M</kbd> to mark the selected file with merge conflicts as resolved
- <kbd>Return</kbd> to insert a newline in the commit message
- <kbd>Opt-Return</kbd> to perform the commit

### Tips

- If you did commit by mistake, you can undo the commit with <kbd>Cmd-Z</kbd> or from the "Edit" menu
 - **IMPORTANT:** If the keyboard focus is on the message text field, then undo / redo will apply to the commit message instead of applying to it the Git repository (press <kbd>Tab</kbd> or click in the file list above to change the keyboard focus)
- If you discard all changes in a file, it will actually be moved to the Trash where you can still retrieve later if needed
- It's possible to only discard some lines from a file instead of the entire file by selecting these lines before clicking on the discard button
- You can view the diff for a specific file with the external diff tool using the action menu (gear icon)
- You can resize the panes by putting your mouse over a divider and dragging
- You can copy the names of the selected files with <kbd>Cmd-C</kbd>

### More Information

- See [this topic](https://github.com/git-up/GitUp/wiki/Viewing-Diffs-in-GitUp) to learn more about the diff area
- See [this topic](https://github.com/git-up/GitUp/wiki/Handling-Merge-Conflicts-in-GitUp) for handling merge conflicts