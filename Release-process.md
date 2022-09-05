## Versioning

```
npx lerna version --no-private --force-publish [--amend]
```

- Don't forget to update peer dependencies of addon packages when necessary!

## Publishing

```
npx lerna publish from-package --no-verify-access
```