---
'angular-generators-schematic': minor
---

`signal-store` has a new option, `--entity-import`: the file your entity type comes from. The store and
its spec now import the type. Before, they used it without importing it and did not compile.

```bash
ng g angular-generators-schematic:signal-store cart --entity Product --entity-import ./product.model
```

The option is required when `--entity` is a type of your own. Without it, the generator stops and
writes nothing. Built-in types such as `string` or `Date` do not need it.

Two other values of `--entity` no longer produce broken code: `Product[]` is stored as a list of
`Product`, not as a list of lists, and two types separated by a comma are rejected.
