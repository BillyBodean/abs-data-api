# Release checklist

Use this when preparing a new `abs-data-api` release for GitHub and ClawHub.

## Working model
- Treat `https://github.com/BillyBodean/abs-data-api` as the canonical repo.
- Treat `~/.openclaw/workspace/skills/abs-data-api` as the local working copy of that repo via submodule.
- Make and commit skill changes inside the submodule first.
- After updating the submodule to a new commit, commit the updated submodule pointer in the main workspace repo.

## Before release
1. Check repo status:
   ```bash
   cd ~/.openclaw/workspace/skills/abs-data-api
   git status
   ```
2. Remove or ignore generated junk:
   - `__pycache__/`
   - `*.pyc`
   - `dist/`
   - `*.skill`
3. Review public-facing contents for accidental junk or private/local-only notes.
4. Sanity-check the skill layout for ClawHub packaging.
5. If the release changes packaging, prompts, presets, or scripts, run at least a representative test pass.

## Standard release flow
```bash
cd ~/.openclaw/workspace/skills/abs-data-api

git add .
git commit -m "Describe the release changes"
git push

git tag vX.Y.Z
git push origin vX.Y.Z

gh release create vX.Y.Z \
  --title "vX.Y.Z" \
  --notes "Summarise the release"
```

## ClawHub publish flow
1. Confirm the skill directory is clean and intentionally publishable.
2. Package or publish from the skill directory using the ClawHub workflow in force at the time.
3. Keep GitHub tag/version and ClawHub version aligned.
4. If packaging generates artifacts like `.skill` bundles, do not commit them unless there is a deliberate reason.

## After release
1. In the main workspace repo, record the new submodule pointer:
   ```bash
   cd ~/.openclaw/workspace
   git add skills/abs-data-api
   git commit -m "Update abs-data-api submodule"
   ```
2. If the release changed the workflow, update this checklist.

## Rule of thumb
- Commit documentation and workflow files that help future maintenance.
- Ignore generated artifacts and local cache junk.
