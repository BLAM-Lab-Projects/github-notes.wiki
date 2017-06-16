If you aren't allowed as an administrator for a Github project, you'll *have* to request changes via pull requests. To do that, you would:

1. Fork the Github repository. From the browser, navigate to the page for the repository and click 'fork' in the top right.
2. Get a local version of the fork (`git clone <url>.git`)
3. Check out a branch (good practice to not work on the master branch, use `git checkout -b <new branch>`)
4. Commit changes to that branch (`git add ...`, `git commit ...`, `git push origin <branch>`)
5. Make a pull request (through Github interface), after making sure that you're up-to-date with the current master (eg http://stackoverflow.com/questions/19758915/keeping-a-branch-up-to-date-with-master)!
6. The maintainer will make comments/suggestions, and merge the branch if desirable. Note that you can update your local/remote branches with new changes in the interim, before the merge.
7. Done! You can delete things now (local repo, remote repo, ...).

Potential Problems (not yet addressed, but googling these terms and/or the error message itself can be informative):
Merge conflicts
