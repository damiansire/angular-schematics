# angular-generators-schematic

## 0.2.0

### Minor Changes

- 6421e45: The generators now run on the Angular 22 devkit, so Node 18 and 20 are no longer supported. Use
  Node 22.22.3 or a later 22.x, 24.15 or a later 24.x, or Node 26 and up.

  Projects with Angular CLI 17 to 22 are supported.

- 36599be: `signal-store` has a new option, `--entity-import`: the file your entity type comes from. The store and
  its spec now import the type. Before, they used it without importing it and did not compile.

  ```bash
  ng g angular-generators-schematic:signal-store cart --entity Product --entity-import ./product.model
  ```

  The option is required when `--entity` is a type of your own. Without it, the generator stops and
  writes nothing. Built-in types such as `string` or `Date` do not need it.

  Two other values of `--entity` no longer produce broken code: `Product[]` is stored as a list of
  `Product`, not as a list of lists, and two types separated by a comma are rejected.

- 36599be: The interceptor that `http-interceptor` generates now retries only `GET`, `HEAD` and `OPTIONS`. Before,
  it also sent a failed `POST`, `PUT`, `PATCH` or `DELETE` again, which could repeat a charge or an order
  that the server had already processed.

  If your backend can safely receive the same request twice, add that method to `IDEMPOTENT_METHODS` in
  the generated file.

  The wait between retries now has a random part, so that many clients do not retry at the same moment.

  Interceptors you have already generated do not change. To get this behavior, generate them again.

- 36599be: You can install the package with `ng add angular-generators-schematic`. It goes into your
  `devDependencies`, and the command lists the generators you can run.

### Patch Changes

- 36599be: The three generators check the name before they write anything. It has to start with a letter and can
  have letters, digits, `.`, `_` and `-`. Use `--path` to choose the folder. Before, a name with quotes
  produced code that did not compile.
