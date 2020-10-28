First of all, you need to have `GH_TOKEN` environment variable set in your terminal:

> GH_TOKEN (required) - Your GitHub authentication token (under Settings > Developer settings > Personal access tokens).

```bash
export GH_TOKEN=... # your token
git checkout master
git pull origin master
git merge origin/develop
npx lerna version --conventional-commits --create-release github --yes
git checkout develop
git pull origin develop
git merge master --no-ff
git push
```