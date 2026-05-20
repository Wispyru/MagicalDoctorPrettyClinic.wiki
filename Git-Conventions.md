# Git Conventions

1. Pull latest version of develop
2. Make a new branch, [examples](#branch-naming)
3. Make your commits
4. Make a pull request
  - Need help? [check this page](https://github.com/Team-Swamp/IceBites/wiki/Artist-git-cheatsheet)
5. Pull newest version of develop
  - For the new stuff that has been added
6. Merge if pull request is approved
  - Approving is done by the lead artist, lead developer or git master
7. The creator of the pull request will merge it.

---

# Branch naming

Every branch name is in English and are all lower case.  
Prefix: `art`, `feature` or `hotfix`  
Subfix: name of asset or feature  
Examples:

- `art/new-asset`
- `feature/player-movement`
- `hotfix/cannot-walk-trough-wall`

For readme.md updates you need to name the branch like this: `readme/patch-X`; `X` is standing for the revision of the readme files.

---

# Commit messages

Every commit is in English. It is treated as a regular sentence. The message needs to start with a verb.

Some examples:

- `Removed comment line`
- `Added game icon`
- `Created class summary`
- `Changes mesh for chefs hat & updated textures for penguin eyes`