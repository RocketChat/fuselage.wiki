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

## Technique 1: Yarn's `link` protocol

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