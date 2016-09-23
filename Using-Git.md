# Using Git


## Create a new branch for to work on a feature
```
git checkout -b <feature-echobot>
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

