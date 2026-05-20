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

# Pull request guide

Pull Request
below here you can see the pull request tab:

<img width="2013" height="750" alt="image" src="https://github.com/user-attachments/assets/bbf2eb5b-3839-4d3f-b9aa-2c636c663037"/>


There are some VERY important steps.
above the green line you can find the branch you are merging into, and what branch will be merged into the branch you selected in the first box.
ALWAYS open a pull request to develop.

in the yellow box you will add the description of your pull request.
for the developers it would be very handy to add all the scripts you edited by adding the path to the scripts you edited between the symbols: "\```". (E.G: ```map/another_map/script.cs```)
Describe what you have changed and feel free to add images or videos fitting the pull request.

above the red like you must assign your lead developer or lead artist depending on the nature of the pull request.