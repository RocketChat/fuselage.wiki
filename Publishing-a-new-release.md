```bash
git checkout master
git pull origin master
git merge origin develop
npx lerna version --conventional-commits --create-release-type
#type y
git checkout develop
git pull origin develop
git merge master --no-ff
git push
```