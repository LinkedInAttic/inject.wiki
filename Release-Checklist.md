# Preflight Checklist
* master is clean and up to date
* vZ.Y.x branch(es) are clean and up to date

# Sync
```
git fetch origin
git checkout master
```

# Tag
```
git tag -a Z.Y.X
```

# Push
```
git push origin
git push origin --tags
```

# Build / test
```
node makefile.js build
```
* Did you verify world was OK in travis?

# Go to LinkedIn
```
git push linkedin
git push linkedin --tags
```



