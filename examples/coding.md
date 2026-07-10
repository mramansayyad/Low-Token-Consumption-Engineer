# Example: Coding

**Task:** Fix a null-pointer bug in a 400-line file's `getUserProfile()` function.

## Without the skill (token-heavy)
- Reads and re-prints the entire 400-line file.
- Rewrites the whole file back with the one-line fix buried inside.
- Adds a paragraph explaining what null pointers are in general.

## With the skill (token-efficient, same quality)
- Reads only the function and its immediate callers.
- Returns a minimal diff:

```diff
- return user.profile.name;
+ return user?.profile?.name ?? null;
```

- One-line note: "Added optional chaining + fallback since `user.profile` can be undefined when the profile hasn't loaded yet."

**Result:** same fix, same correctness, ~90% fewer tokens — nothing about the bug's diagnosis or edge-case handling was dropped.
