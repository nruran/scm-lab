1. Why is commit history useful when maintaining software?
Commit history records how and why code changed over time, giving maintainers context instead of just raw lines of code. When a bug appears, developers can trace recent changes or use tools like git bisect to pinpoint the exact commit that introduced the issue. It also makes rolling back broken changes straightforward and helps teammates understand past design decisions before modifying existing features.

2. What is the difference between GitHub?
Git is a distributed version control tool that runs locally on your computer to track file changes, manage branches, and maintain history. GitHub is a cloud-based hosting and collaboration platform built around Git repositories. While you can use Git completely offline without GitHub, GitHub adds remote storage, code reviews via pull requests, issue tracking, and team permissions.

3. What risk is reduced by using branch and pull requests?
Branches and pull requests reduce the risk of pushing broken, incomplete, or unreviewed code directly into the main codebase. Isolating work on a separate branch keeps the primary production or main branch stable while you experiment or build a feature. A pull request creates a review checkpoint where teammates can spot logic bugs, style issues, or merge conflicts before changes are merged. 

4. Which Git commands change your computer, which change GitHub?
Commands like git init, git add, git commit, git checkout or git switch, and git merge change files, branches, or history in your local repository on your computer. Commands like git push send your local commits to GitHub, while git fetch and git pull bring updates from GitHub down to your machine. Even git clone primarily writes a copy of the repository onto your computer from GitHub.