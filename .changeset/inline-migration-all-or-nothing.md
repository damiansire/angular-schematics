---
'angular-inline-migration-schematic': minor
---

If a file fails, the migration now ends with an error and changes nothing in your project. Before, it
ended as if everything had gone well and could leave that file half migrated.

It also ends with an error when the `--path` folder does not exist or is empty. The last line of the
output counts the files that were migrated, skipped and failed.
