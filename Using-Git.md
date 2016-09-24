# Using Git

## Git Style

We follow a simple branching workflow using git, where each feature or bug is developed on its own branch and then merged into master following an approval from another team member. Features should be kept as small as possible, with many merges back into master, as this avoids many merge conflicts. Branches should also be rebased regularly from master, as described below. 

## Naming conventions

### Branch naming
Branch names are kept as short as possible, with one or two words describing the feature being worked on. Bug fix branches start with 'fix-', and words are always separated using hyphens. Some examples of good branch names:
`fix-infinite-loop`
`user-registration`
`extend-group-size`

### Commit messages
Commit messages should be in imperative and  the title should be kept as short as possible while still being informative. Good commit messages are `add user registration system`, `fix infinite loop`, etc. After the first line, more information can be added as necessary, often in a bullet point style. This includes references to issues, bugs, etc.

```
add user registration system

* Add logic for registering new users 
* Add required DB models
* See issue: https://<blah>
```



## Create a new branch to work on a feature and push it to origin
```
git checkout -b <feature-echobot>
```
You can do any work you like in the feature branch and push to it for testing and backup. 

## Push to your feature branch
```
git push origin <feature-echobot>
```

## Getting your feature reviewed
Once you're happy with the feature, you can request for it to be merged into master. First rebase from master to pull in any changes that happened while you were working on your feature. Then push to your branch and open a pull request on GitHub. If the rebase results in a merge conflict, you'll have to fix that first

```
git checkout <feature-echobot>
git pull --rebase
git rebase master
git push origin <feature-echobot>
```

## Merge your feature into master (after review)
```
git checkout <feature-echobot>
git pull --rebase
git checkout master
git pull --rebase
git merge <feature-echobot>
git push -f origin master
```

