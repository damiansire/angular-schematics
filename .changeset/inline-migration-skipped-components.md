---
'angular-inline-migration-schematic': patch
---

Two cases that used to produce wrong code are now left as they are, with a warning:

- A file with more than one `@Component`. Before, only the last one was migrated. Split the file and run
  the migration again.
- Inline `styles` in a component that also has `styleUrl`. Before, the migration added `styleUrls` next
  to it, and Angular does not accept both.
