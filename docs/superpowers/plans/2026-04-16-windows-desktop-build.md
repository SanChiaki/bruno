# Windows Desktop Build Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Add a GitHub Actions workflow that builds Bruno's Windows installer, uploads the installer artifacts, and uploads them to an existing GitHub Release on `v*` tags.

**Architecture:** Keep the change self-contained by adding one Windows-only workflow under `.github/workflows/`. Reuse the existing shared dependency setup action and the repository's Node-based Electron build entrypoint so the job works on Windows runners without relying on shell-specific scripts.

**Tech Stack:** GitHub Actions, PowerShell, Node.js, electron-builder, GitHub CLI

---

### Task 1: Correct the design doc for the Windows build entrypoint

**Files:**
- Modify: `docs/superpowers/specs/2026-04-16-windows-desktop-build-design.md`
- Test: `docs/superpowers/specs/2026-04-16-windows-desktop-build-design.md`

- [ ] **Step 1: Update the spec text to use the Node-based Windows entrypoint**

Edit `docs/superpowers/specs/2026-04-16-windows-desktop-build-design.md` so the build job section says the workflow runs `npm run build:web` and `npm run build:electron`, and explain that `build:electron:win` is shell-based and should not be used on Windows runners.

- [ ] **Step 2: Review the edited spec for consistency**

Run:

```bash
sed -n '1,220p' docs/superpowers/specs/2026-04-16-windows-desktop-build-design.md
```

Expected: the build job description references `build:web` and `build:electron`, with no remaining recommendation to use `build:electron:win` in the workflow.

### Task 2: Add the Windows packaging workflow

**Files:**
- Create: `.github/workflows/desktop-build-windows.yml`
- Test: `.github/workflows/desktop-build-windows.yml`

- [ ] **Step 1: Write the workflow file**

Create `.github/workflows/desktop-build-windows.yml` with this structure:

```yaml
name: Windows Desktop Build

on:
  workflow_dispatch:
  push:
    tags:
      - 'v*'

jobs:
  build-windows:
    name: Build Windows Installer
    runs-on: windows-latest
    timeout-minutes: 90
    permissions:
      contents: write
    steps:
      - uses: actions/checkout@v6

      - name: Setup Node Dependencies
        uses: ./.github/actions/common/setup-node-deps

      - name: Build web app
        shell: bash
        run: npm run build:web

      - name: Build Windows desktop installer
        shell: bash
        run: npm run build:electron

      - name: Upload Windows build artifacts
        uses: actions/upload-artifact@v6
        with:
          name: bruno-windows-build-${{ github.run_number }}
          if-no-files-found: error
          path: |
            packages/bruno-electron/out/*.exe
            packages/bruno-electron/out/*.yml
            packages/bruno-electron/out/*.blockmap

      - name: Upload assets to GitHub Release
        if: startsWith(github.ref, 'refs/tags/v')
        shell: pwsh
        env:
          GH_TOKEN: ${{ github.token }}
        run: |
          $files = Get-ChildItem -Path "packages/bruno-electron/out" -File | Where-Object {
            $_.Extension -in @(".exe", ".yml", ".blockmap")
          } | Select-Object -ExpandProperty FullName

          if (-not $files) {
            throw "No Windows release assets were generated."
          }

          gh release upload $env:GITHUB_REF_NAME $files --clobber
```

- [ ] **Step 2: Parse the workflow file to verify valid YAML**

Run:

```bash
node -e "const fs=require('fs'); const yaml=require('js-yaml'); yaml.load(fs.readFileSync('.github/workflows/desktop-build-windows.yml','utf8')); console.log('workflow yaml ok');"
```

Expected: prints `workflow yaml ok`.

- [ ] **Step 3: Check the workflow for the required commands**

Run:

```bash
rg -n "build:web|build:electron|upload-artifact|gh release upload" .github/workflows/desktop-build-windows.yml
```

Expected: all four strings appear in the workflow file.

### Task 3: Verify the final diff

**Files:**
- Modify: `docs/superpowers/specs/2026-04-16-windows-desktop-build-design.md`
- Create: `.github/workflows/desktop-build-windows.yml`
- Test: `.github/workflows/desktop-build-windows.yml`

- [ ] **Step 1: Run a whitespace-safe diff check**

Run:

```bash
git diff --check
```

Expected: no output.

- [ ] **Step 2: Review the final patch**

Run:

```bash
git diff -- docs/superpowers/specs/2026-04-16-windows-desktop-build-design.md .github/workflows/desktop-build-windows.yml
```

Expected: the diff only contains the spec correction and the new Windows workflow.

- [ ] **Step 3: Commit the workflow change**

Run:

```bash
git add docs/superpowers/specs/2026-04-16-windows-desktop-build-design.md docs/superpowers/plans/2026-04-16-windows-desktop-build.md .github/workflows/desktop-build-windows.yml
git commit -m "ci: add windows desktop build workflow"
```
