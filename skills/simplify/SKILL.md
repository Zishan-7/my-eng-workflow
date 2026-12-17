---
name: simplify
description: Simplify changed code while preserving behavior.
---

Look for unnecessary wrappers, flags and obsolete code in the diff. Share logic only when callers should change together.

Prefer named conditions over dense expressions. Keep unrelated cleanup separate.

If asked only for suggestions, stop there.

Before refactoring a money path, large service or other risky code, explain how it works today, what could break, the safer alternative and how you'd check it. Get explicit approval.

Make the smallest useful cleanup. Run relevant checks before and after.
