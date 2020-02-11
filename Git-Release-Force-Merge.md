![git_strategy](uploads/164d8c67a12fff3a7dab39bc52b3cdb6/git_strategy.png)

Create a branch that you would like to release to branch "live" (or master). In this example we have created a "feature" branch from staging and named it 0.12.0 which refers to the release version.




## Before you touch anything
```
git stash
git status # if anything shows up here, move it to your desktop
```

## Now prepare live
```
git checkout live
git pull # if there is a problem in this step, it is outside the scope of this answer
```

## Get feature (0.12.0) all dressed up
```
git checkout 0.12.0
git merge --strategy=ours live
```
## Go for the kill
```
git checkout live
git merge --no-ff 0.12.0
```