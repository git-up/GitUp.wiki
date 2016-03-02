[[images/13.png]]

### Overview

Quick View lets you see detailed information and full diff for any commit in the repo. You can enter Quick View by pressing `Spacebar` for the selected commit in the [Map view](https://github.com/git-up/GitUp/wiki/Using-GitUp-Map-View), the selected [search results](https://github.com/git-up/GitUp/wiki/Using-GitUp-Search), the selected tag in the [tag list](https://github.com/git-up/GitUp/wiki/Browsing-Tags-with-GitUp), or the selected commit in the HEAD ancestors.

Use the up and down arrow buttons in the toolbar to navigate to the next or previous commit. What is the next or previous commit depends on the context in which Quick View was called. For instance, if called from the Map view, next and previous refer to ancestors and descendants, but for the search results, they refer to the previous or next entry in the result list.

> If you press <kbd>Opt-Spacebar</kbd> instead of <kbd>Spacebar</kbd>, GitUp will launch the external diff tool to view the diff. You can change the external diff tool used by GitUp in the app preferences.

### Keyboard Shortcuts

- <kbd>Esc</kbd> or `Spacebar` to exit
- <kbd>Arrow up</kbd> & <kbd>Arrow down</kbd> to jump to a different file
- <kbd>D</kbd> to view the diff for the selected file with the external diff tool
- <kbd>Cmd-Arrow up</kbd> to load the previous commit (see above)
- <kbd>Cmd-Arrow down</kbd> to load the next commit (see above)

### Tips

- You can restore a file in the working directory to the version from the commit in Quick View using the action menu (gear icon)
- You can resize the panes by putting your mouse over a divider and dragging
- You can copy the names of the selected files with <kbd>Cmd-C</kbd>

### More Information

- See [this topic](https://github.com/git-up/GitUp/wiki/Viewing-Diffs-in-GitUp) to learn more about the diff area