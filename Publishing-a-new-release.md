First of all, you need to have `GH_TOKEN` environment variable set in your terminal:

> GH_TOKEN (required) - Your GitHub authentication token (under Settings > Developer settings > Personal access tokens).

```bash
export GH_TOKEN=... # your token
```
```bash 
git checkout master
```
```bash
git pull origin master
```
Merge with develop without [fast forward](https://i.stack.imgur.com/rTxx9.png){:target="_blank"}:
```bash
git merge --no-ff origin/develop
```
Make sure to run yarn to assure all packages are properly installed:
```bash
yarn 
```
_Optional step to verify changes with flag `dry-run`:_
```bash
yarn bump --commit --tag --dry-run
```
Bumps and verifies new current version based on last commits, using [npm standard-version](https://www.npmjs.com/package/standard-version){:target="_blank"}
```bash
yarn bump --commit --tag
```
_Optional step to check if the latest commit is the core commit related to the release:_
```bash
git log
```
Push to origin (remote):
```bash
git push
```

Steps to merge branch master into develop:
```bash
git checkout develop
```
```bash
git pull origin develop
```
```bash
git merge master --no-ff
```
```bash
git push
```
