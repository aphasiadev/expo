---
'expo-modules-cli': patch
---

Stop emitting a default `requireOptionalNative` export from `expo-modules typegen` so the generated file only declares types, enums, and `NativePackage`. Pass `NativePackage` to `requireNative` or `requireOptionalNative` in your package's own TypeScript code instead.
