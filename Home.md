Welcome to the socicon wiki!

## Command line to update the CHANGELOG.md
```
git checkout main
git log $(git tag --sort=taggerdate | tail -1)..HEAD --pretty=format:"- %s"
```

## Create the tag
```
git checkout main
git tag -a v1.0.0 -m "Version 1.0.0"
git push origin v1.0.0
```
