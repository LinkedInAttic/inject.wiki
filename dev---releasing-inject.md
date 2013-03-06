First, TRY A PULL REQUEST on the web. I swear, it will keep you more sane

1. go to https://github.com/linkedin/inject/issues?milestone=10&sort=updated&state=closed see changes since last RC or build
2. go to https://github.com/linkedin/inject/pull/new/linkedin:v0.4.x...master where v0.4.x is your release branch target
3. Pile in issues, make sure the diff is sane, and submit. Target the milestone!


```
INJECT_RELEASE_DIR
inject_0.4.1
a versioned release, directory friendly

V_STYLE_RELEASE_X_ID
v0.4.x
a versioned release with the "X" build value, starting with a "v"

RC_STYLE_RELEASE_ID
0.4.1rc1
a non "v" style release ID, never with an "X" build. The "rc" is optional
```

# Check out the code
```
git clone git@github.com:linkedin/inject.git INJECT_RELEASE_DIR
git branch --track V_STYLE_RELEASE_X_ID origin/V_STYLE_RELEASE_X_ID
git checkout V_STYLE_RELEASE_X_ID
```

# Manual Merge (if required)
```
git merge master
# (resolve any conflcits if required)
git push origin V_STYLE_RELEASE_X_ID:V_STYLE_RELEASE_X_ID
```

# Tagging the formal release
```
git tag -a RC_STYLE_RELEASE_ID
git push --tags origin
```

# Build the code
```
# this is 0.4.1 and earlier
git checkout V_STYLE_RELEASE_X_ID
git submodule init
git submodule update
npm install
node makefile.js build

# this is 0.4.2 and newer
git checkout V_STYLE_RELEASE_X_ID
git submodule init
git submodule update
npm install
grunt build
```

# Create Release ZIP
```
# 0.4.1 and older
cd artifacts
mv inject-dev inject-RC_STYLE_RELEASE_ID

# 0.4.2 and newer
cd artifacts
# zip the new artifact dir you made
```

Create ZIP in Finder (we'll move to tar someday...)

# Check out a gh-pages and put in releases!
```
git clone git@github.com:linkedin/inject.git inject-gh-pages
git branch --track gh-pages origin/gh-pages
git checkout gh-pages
git reset --hard origin/gh-pages
open .
# insert release under /releases/*
```