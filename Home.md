# Welcome to the iOVECLIM wiki!

WARNING: his page is under construction, iLOVECLIM is undergoing a number of structural changes twoards a 2.0.0 version

## Content

- [[Installation Guide|Install-Guide]]
- Your first iLOVECLIM run
- For i-operator developpers: update of the detached head can be done with:

(You know who you are)

    After update of i-operator itself (in iLOVECLIM)

    `git submodule update --remote --merge`

    `git add ...`

    `git commit ...`

[For the merging between branches when no automatic merge pull is possible]
```shell
git clone -b devel https://github.com/FRATRES-E/iloveclim.git iloveclim-devel
git merge origin/main
git diff ...
git commit -m "Merged back the main into the devel branch"
git push```

