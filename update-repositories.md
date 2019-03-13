```
# script for pulling in all subfolders

# start from …/data

for dir in (ls)
  cd $dir
  cd .sync
  git pull
  cd ../..
end
```