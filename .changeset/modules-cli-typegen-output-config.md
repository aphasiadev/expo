---
'expo-modules-cli': patch
'expo-modules-autolinking': patch
---

Change the default `expo-modules typegen` output file from `src/native.types.ts` to `src/native.generated.ts`, and support configuring a custom output path via `typegen.output` in `expo-module.config.json`. Existing files with doc comments can be renamed from `src/native.types.ts` to `src/native.generated.ts` before re-running `expo-modules typegen` to keep those comments.
