> GitUp has been around since early 2015, is used regularly by thousands of professional software engineers, and has been demonstrated to be very stable and extremely reliable. In a nutshell, GitUp is no less safe to use for production work than any other Git client.
>
> *You can even check out the [entire source code](https://github.com/git-up/GitUp) for yourself!*

### Core
- GitUp has been extensively optimized and tested on repositories up to 150,000 commits, thousands of files and dozens of branches & tags, which is an order of magnitude more than the vast majority of repos out there.
 - However GitUp is not presently designed nor optimized for *very* large repositories, especially ones with huge amount of files (e.g. like Google Chromium with 80,000 files), and will be [quite slow with them](http://forums.gitup.co/t/gitup-is-extremely-slow-on-repository-with-huge-amount-of-files/108).
- Only a subset of [Git hooks](http://git-scm.com/docs/githooks) are supported: `pre-commit`, `commit-msg`, `post-commit` and `pre-push`.
 - Since Git hooks are run directly from GitUp instead of being executed from the Terminal's shell like with Git command line, some environment variables will differ and this could affect the behavior of the hooks.
- GitUp does not run [Git attribute filters](http://git-scm.com/docs/gitattributes) (this includes the new [Git LFS](https://git-lfs.github.com/) from GitHub)
- GitUp ignores the actual value of the `core.precomposeUnicode` [Git configuration option](http://git-scm.com/docs/git-config) and assumes it's always true (which should really be the case on OS X anyway).
- [Git shallow clones](http://www.perforce.com/blog/141218/git-beyond-basics-using-shallow-clones) are not fully supported: fetching may not work in all cases and merges may not either.
- SSH config files (typically located at `~/.ssh/config`) are ignored by GitUp since it uses libssh2 and not the ssh tool for SSH remote operations.
 - GitUp first attempts to find SSH private keys using the [ssh-agent](https://help.github.com/articles/generating-ssh-keys/#step-3-add-your-key-to-the-ssh-agent)
 - It then tries all private key files in `~/.ssh/`
- Pattern based exceptions in Git attribute files are not taken into account [due to a bug in libgit2](https://github.com/libgit2/libgit2/issues/3224).
- The diff engine assumes all text is UTF-8 encoded.
- Diffs of large single-line files e.g. minified JS / CSS [can be slow](http://forums.gitup.co/t/very-long-load-time-on-diffs-of-large-single-line-files/211).

### Interface
- Even if backward compatible to OS X 10.8.0, GitUp has only been actively tested on OS X 10.10 and later, so **it's highly recommended you use a recent version of OS X**.
 - The window title bar [doesn't appear when in full-screen mode on OS X 10.8 / 10.9](http://forums.gitup.co/t/repo-name-not-displayed-in-fullscreen-mode-on-10-8-10-9/84).
- The Map view can sometimes [incorrectly render the further left branch as a dotted line if Virtual Tips are enabled](http://forums.gitup.co/t/virtual-branch-tips-sometimes-causes-the-entire-mainline-branch-to-render-dotted/215).
- Creating merge requests across projects is not supported for GitLab.