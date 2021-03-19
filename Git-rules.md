This page will explain you all rules applied to this repository. If you have no experience with git I **highly** recommend to do some tutorial.

## Branches
Currently we have main branch and 5 product branch. Each of them require review before commit and to pass sanity checks. If you work on something you should create your own branch. After it is finish, you should merge it to your product branch. After product can be used by another team members, it should be merged to main. If you want to create new branch, you should use [kebab-case](https://en.wikipedia.org/wiki/Letter_case#Special_case_styles) format e.g. image-processing

## Commits
All your commits should be well-named. Name should describe in few words, what was made in this commit e.g. Added method X, fix method Y, remove redundant code. After title commits should have a description, which will tell more information about this commit.

## Merge to product
All PR to product branch must be approved by minimum 1 person and pass sanity tests. Reviewer should be able to understand what and why was **without** asking developer. If something is unclear or some mistake was found, it should be fixed. If your PR have one commit, you may apply fixes as normal commits and then squash all changes. But if your PR have multiply commits, you should ammend proper commits. Please follow this [tutorial](https://git-scm.com/book/en/v2/Git-Tools-Rewriting-History)if you don't know how to do it. After process of review you can merge your changes. If your commits looks like: add method, fix, fix you should squash all commits to one.

## Merge to master
If your product can be used by another team members, you should merge it to master. Make sure, that everything works fine.