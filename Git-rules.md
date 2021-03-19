This page will explain you all rules applied to this repository. If you have no experience with Git I **highly** recommend to do some tutorial.

## Branches
Currently we have a main branch and 5 product branches. Each of them requires a review before commit and to pass sanity checks. If you work on something, you should create your own branch. After it's finished, you should merge it to your product branch. After product branch is ready to be used by another team members, it should be merged to main branch. If you want to create new branch, you should use [kebab-case](https://en.wikipedia.org/wiki/Letter_case#Special_case_styles) format e.g. image-processing

## Commits
All your commits should be well-named. Name should describe in few words, what was made in this commit e.g. Added method X, fixed method Y, removed redundant code. Commits should have a description after the title, which will tell more specific information about this commit.

## Merging to product branch
All PR (pull reqest) to product branch must be approved by at least one person and pass sanity tests. Reviewer should be able to understand what and why was changed/added **without** asking developer. If something is unclear or some mistakes were found, it should be fixed. If your PR have one commit, you may apply fixes as normal commits and then squash all changes. But if your PR have multiply commits, you should ammend proper commits. Please follow this [tutorial](https://git-scm.com/book/en/v2/Git-Tools-Rewriting-History) if you don't know how to do it. After the reviewing process you can merge your changes. If your commits looks like e.g.: add method, fix, fix you should squash all commits to one.

## Merge to master
If your product branch is ready to be used by other team members, you should merge it to master. Make sure, that everything works fine. You also should place tag after merge, describing what was added in this version.(computer vision based on OpenCv added, added drone connection etc)