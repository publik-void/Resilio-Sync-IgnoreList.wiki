```
# dumb but working script to pull the IgnoreList repos into newly created .sync subfolders

# start from …/data

for dir in (ls)
  cd $dir
  cd .sync
  rm .gitignore
  rm -rf .git
  git init
  git remote add origin https://github.com/publik-void/Resilio-Sync-IgnoreList.git
  git fetch
  rm IgnoreList
  git checkout origin/master
  git reset HEAD origin/master
  git checkout -t origin/master
  cd ../..
end
```
