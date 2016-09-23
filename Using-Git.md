# Using Git


## Create a new branch to work on a feature and push it to origin
```
git checkout -b <feature-echobot>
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

