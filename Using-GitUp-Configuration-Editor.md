[[images/8.png]]

### Overview

GitUp makes it easy to understand and modify the [Git configuration options](http://git-scm.com/docs/git-config) affecting your local repository. It clearly indicates at which level each option is defined (local, global or system) and provides inline help to understand what the option does.

Select "Repository" menu > "Edit Configuration..." to show the Configuration Editor. Options that are not defined at the local level appear on a green background. If an option exists at a non-local level but is also overridden at the local level, it will be displayed on a red background.

### Keyboard Shortcuts

- <kbd>Return</kbd> to edit the selected option
- <kbd>N</kbd> to add a new option
- <kbd>Delete</kbd> to delete the selection option

### Tips

- You can also double-click on an option to edit it
- You can copy the selected option name and value with <kbd>Cmd-C</kbd> or "Edit" menu > "Copy"

### Known Issues & Limitations

- If there are duplicate options with the same name at the same level, only one will be displayed and which one is undefined