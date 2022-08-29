These are some techniques applied when we need to iterate over some components in use at our flagship project and Storybook is not enough.

All the examples assume the worktree directories are siblings disposed like this:

```
- fuselage
  - .git
  - packages
    - ...
  - ...
- Rocket.Chat
  - .git
  - apps
    - meteor
      - ...
    - ...
  - ...
```

# Technique 1: Yarn's `link:` protocol

## Do

Run `webpack` in watch mode on `@rocket.chat/fuselage`:

```sh
cd fuselage/packages/fuselage
yarn webpack --mode development --watch
cd -
```

Add a relative-path link resolution for `@rocket.chat/fuselage` on the root `package.json`:

```jsonc
// Rocket.Chat/package.json
{
  // ...
  "resolutions": {
    // ...
    "@rocket.chat/fuselage": "link:../fuselage/packages/fuselage"
  }
}
```

Update `yarn.lock`:

```sh
cd Rocket.Chat
yarn
cd -
```

## Undo

To undo the link when your work is done:

```sh
cd Rocket.Chat
yarn unlink --all ../fuselage
cd -
```
### Notes

<details>
<summary>Why not use `yarn link`?</summary>

Usually the same result could be achieved through `yarn link` command, but it appears that Yarn prefers the `portal:` protocol ([source](https://yarnpkg.com/features/protocols)) and it's not suited for this usage as some dependencies between the worktrees collide:

```sh
yarn link ../fuselage/packages/fuselage                                                                                                                                                                                    26581ms 
➤ YN0000: ┌ Resolution step
➤ YN0001: │ Error: @rocket.chat/css-in-js@workspace:~: Workspace not found (@rocket.chat/css-in-js@workspace:~)
    at ze.getWorkspaceByDescriptor (/Users/tasso/Projetos/Rocket.Chat/.yarn/releases/yarn-3.2.0.cjs:441:3273)
    at md.getCandidates (/Users/tasso/Projetos/Rocket.Chat/.yarn/releases/yarn-3.2.0.cjs:394:29907)
    at wd.getCandidates (/Users/tasso/Projetos/Rocket.Chat/.yarn/releases/yarn-3.2.0.cjs:395:1281)
    at wd.getCandidates (/Users/tasso/Projetos/Rocket.Chat/.yarn/releases/yarn-3.2.0.cjs:395:1281)
    at /Users/tasso/Projetos/Rocket.Chat/.yarn/releases/yarn-3.2.0.cjs:441:7765
    at Pg (/Users/tasso/Projetos/Rocket.Chat/.yarn/releases/yarn-3.2.0.cjs:394:11098)
    at le (/Users/tasso/Projetos/Rocket.Chat/.yarn/releases/yarn-3.2.0.cjs:441:7745)
➤ YN0000: └ Completed in 0s 391ms
➤ YN0000: Failed with errors in 0s 398ms
```
</details>

# Technique 2: Already merged PR

Usually, the versions kept on the core package (Rocket.Chat) are set to `@next`. This means that merged PR's that were merged to develop and wen't through the CI/CD (usually takes a few minutes after merge) are released as a `-dev` version. Unfortunately, running `yarn install` doesn't always update packages set to @next. This means that to test this new version, the following has to be done.

### On Core repository root, run:

Clean 'node_modules' and 'yarn.lock':

`find . -name 'node_modules' -type d -prune -exec rm -rf '{}' + `

`rm -rf ./yarn.lock`

Clean yarn cache:

`yarn cache clean --all`

Install packages and build modules:

`yarn && yarn build`

It may take some extra time but ensures the package installed will be the correct, newer version.


