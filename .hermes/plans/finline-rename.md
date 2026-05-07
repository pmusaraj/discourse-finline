# Finline rename plan

1. Rename theme metadata:
   - theme name: `Finline`
   - color scheme: `Finline light`
2. Rename local repo/folder:
   - from `/Users/pmusaraj/Projects/discourse-payway-fintech-theme`
   - to `/Users/pmusaraj/Projects/discourse-finline`
3. Preserve existing CSS guardrail work in `common/common.scss`; no style refactor requested in this rename.
4. Import into local Discourse by renaming existing theme `Payway fintech inspired` to `Finline` so theme id 7 is preserved, then import from the renamed local folder.
5. Verify metadata, imported SCSS, compiled stylesheet, `git diff --check`, and SCSS compilation.
