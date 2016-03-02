[[images/10.png]]

### Overview

One of GitUp most useful feature is commit rewriting. You can use to fix a typo in an old commit, add comments to your source code, apply code review requested changes, etc...

To rewrite a commit, simply select it in the Map view and choose "Rewrite" in the contextual menu or press `W` on the keyboard. Note that your repository must be a clean state before starting a rewrite operations, so [stash](https://github.com/git-up/GitUp/wiki/Using-GitUp-Stashes-View) first any pending changes.

### Rewriting in Action

Once commit rewriting has started, your repository has been rolled back to the commit to rewrite, and the files in the working directory are as they were in that commit.

From this point on, edit the files in the working directory as you normally would e.g. with TextMate, Xcode, etc... The file list and diff area will reflect live what the rewritten commit would be.

When you are done editing the files, just click "Continue..." and provide an updated commit message if needed before confirming the rewrite.

> **WARNING:** While rewriting a commit, avoid doing any Git operations with the Git command line or any other Git client as you may confuse GitUp.

### Keyboard Shortcuts

- While in the rewriting view:
 - <kbd>Arrow up</kbd> & <kbd>Arrow down</kbd> to jump to a different file
 - <kbd>O</kbd> to open the selected file with its default editor
 - <kbd>D</kbd> to view the diffs for the selected file(s) with the external diff tool
 - <kbd>Esc</kbd> to cancel commit rewriting
 - <kbd>Return</kbd> to continue and enter the message view
- While in the message view:
 - <kbd>Return</kbd> to insert a newline in the commit message
 - <kbd>Opt-Return</kbd> to save the rewritten commit
 - <kbd>Esc</kbd> to return to the rewriting view

### Tips

- If you botched your commit rewriting, just undo with <kbd>Cmd-Z</kbd> or from the "Edit" menu
- It's possible to only discard some lines from a file instead of the entire file by selecting these lines before clicking on the discard button
- You can view the diff for a specific file with the external diff tool using the action menu (gear icon)
- You can resize the panes by putting your mouse over a divider and dragging

### More Information

- See [this topic](https://github.com/git-up/GitUp/wiki/Viewing-Diffs-in-GitUp) to learn more about the diff area