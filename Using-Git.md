# Using Git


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

