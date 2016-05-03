To make a new repository (either from a new folder or existing one), make that folder (if it doesn't exist), then
```
cd folder
git init
```
One of the first things you might want to do is make a "gitignore" file, eg.
```
notepad .gitignore
```
This file tells git which files/file extensions to ignore. Wildcards are allowed. An example would be:
```
*.txt
junk.sdf
*/*.png
```
This would ignore all ".txt" files on the top-level directory, the specific file "junk.sdf" on the top level, and all ".png" files in all subdirectories.

Now, it's time to make the first commit. Type
```
git add --all 
```
which tells git to track all files (alternatively, `git add file.txt` would suffice for specific files),
```
git commit -m "First commit" 
```
The `-m` flag allows you to put a brief message without use of a text editor. `git commit` drops you in the default text editor, and allows for more thorough prose.


***
Now that the local repository is ready to go, head over to github.com and create a repo using the menu in the upper right corner.

![](https://raw.githubusercontent.com/BLAM-Lab-Projects/github-notes/master/newrepo.png)

Enter a repository name that matches your local repo name (not required, but nice for bookkeeping), then click the "Create Repository" button. Avoid adding a gitignore, readme, or license from the Github side.

Now, in the local repo, type something along the lines of:
```
git remote add origin https://github.com/myname/myrepo.git
git push -u origin master
```

It may prompt you for your Github username and password. Enter these, and now your first changes have been pushed!