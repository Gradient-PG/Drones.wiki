This page contains all rules pertaining to this repository. If you have no (or very little) experience with Git, it is **highly** recommended to read the following carefully, and do some practise beforehand.

## Branches
Currently we have a main branch and 5 product branches. Each of them requires a review approval before apllying new commit. It is also required to pass sanity checks. While working on something, you should create your own branch. After it's all finished, you should merge your feature to the proper product branch. After product branch is ready to be used by another team members, it should be merged to main branch. Ne branches should be named using [kebab-case](https://en.wikipedia.org/wiki/Letter_case#Special_case_styles) format e.g. image-processing

## Commits
All your commits should be well-named. Name should describe in few words, what was made in this commit e.g. "add method X", "fix method Y", "remove redundant code". Commits should have a description after the title, which will tell more specific information about this commit.

## Merging to product branch
All PRs (pull requests) to product branch must be approved by at least one person and pass sanity tests. Reviewer should be able to understand what and why it was changed/added **without** asking the developer. If something is unclear or some mistakes were found, it should be communicated to the author and therefore fixed. 
If your PR have one commit, you may apply fixes as normal commits and then squash all changes. But if your PR have multiply commits, you should amend proper commits. Please follow this [tutorial](https://git-scm.com/book/en/v2/Git-Tools-Rewriting-History) if you don't know how to do it. After the reviewing process you can merge your changes. If your commits looks like e.g.: "add method", "fix", "fix" you should squash all commits to one.
It is generally prefered to have one commit per PR, so keep in mind that it shouldn't be too long, not to mess up the review process.

## Merge to master
If your product branch is ready to be used by other team members, you should merge it to master. Make sure, that everything works fine after submitting the change. You also should place tag after merge, describing what was added in this version.("computer vision based on OpenCv added", "added drone connection" etc.).