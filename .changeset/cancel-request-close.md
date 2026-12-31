---
"@x-dialog/react": patch
---

Docs: Cancel buttons should call `useDialog().requestClose`, which runs the close guard, not `dismiss`, which skips it. The `dismiss`, `DialogCloseGuard` and `useDialogCloseGuard` JSDoc now say so, and every example, recipe and the agent skill wire Cancel this way.
