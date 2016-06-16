It's straightforward to retrieve existing projects from Github, Gitlab, ...

For example, to get the Kinereach code,

```
git clone https://github.com/blam-lab-projects/experiment-code.git
```

This gives you all available branches locally (master by default). To check out a new branch, just use

```
git checkout <branch_name>
```

To keep up-to-date (given no local changes), just use
```
git pull
```

or 

```
git fetch && git merge
```