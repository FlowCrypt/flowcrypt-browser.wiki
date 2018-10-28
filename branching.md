Remove stable branch and choose a new commit from master as a basis for stable branch
```
git checkout master
git branch -d stable
git branch stable HASH
git push origin stable
```