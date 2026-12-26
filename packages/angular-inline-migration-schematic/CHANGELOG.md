# angular-inline-migration-schematic

## 0.3.0

### Minor Changes

- 36599be: If a file fails, the migration now ends with an error and changes nothing in your project. Before, it
  ended as if everything had gone well and could leave that file half migrated.

  It also ends with an error when the `--path` folder does not exist or is empty. The last line of the
  output counts the files that were migrated, skipped and failed.

- 6421e45: The migration now runs on the Angular 22 devkit, so Node 18 and 20 are no longer supported. Use
  Node 22.22.3 or a later 22.x, 24.15 or a later 24.x, or Node 26 and up.

  Projects with Angular CLI 17 to 22 are supported.

- 36599be: You can install the package with `ng add angular-inline-migration-schematic`. It goes into your
  `devDependencies`, and the command tells you how to run the migration.

### Patch Changes

- 36599be: Two cases that used to produce wrong code are now left as they are, with a warning:

  - A file with more than one `@Component`. Before, only the last one was migrated. Split the file and run
    the migration again.
  - Inline `styles` in a component that also has `styleUrl`. Before, the migration added `styleUrls` next
    to it, and Angular does not accept both.

## 0.2.0

### Minor Changes

- f8e9e99: Primer release gestionado con Changesets. El paquete queda listo para publicarse
  en npm bajo su nombre canónico `angular-inline-migration-schematic` (versionado y
  changelog reproducibles, tipado en modo `strict` pleno y CI que gatea
  build + typecheck + tests).
