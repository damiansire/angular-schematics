---
'angular-generators-schematic': patch
---

The three generators check the name before they write anything. It has to start with a letter and can
have letters, digits, `.`, `_` and `-`. Use `--path` to choose the folder. Before, a name with quotes
produced code that did not compile.
