

## Branche creation

New branches are created 

### Purpose

Each branch has specific purpose why it was created. Once that purpose has been achieved it should be merged into it's "parent" branch or left be (in case of some experiments or deadends).

If the banch needs some generic code addition to the project, that can (or must) be used by others, then it should be done in separate branch and then rebased on top of it's merge commit.

## Merging

### Where to merge

Branches should be always merged into the branch from which they split. In most cases that is going to be main, but in case of story branches from which more feature branches split up, they all should be merged back into the story branch. This also means that story branch should be meged back into main only when all it's feature branches have been either merged or abandoned.

### Rebase

Before each merge the branch should first be rebased onto the current state of it's "parent" branch. Durring this rebase you should fix any conflicts. Before merging ALWAYS check if you didn't brake anything (in most cases this happens only if there are merge conflicts). This should be also cover by regression tests, but it the current state of developlment such tests are not present.


