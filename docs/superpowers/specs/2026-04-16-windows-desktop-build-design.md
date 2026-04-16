# Windows Desktop Build Workflow Design

## Summary

This change adds a GitHub Actions workflow that builds Bruno's Windows desktop installer from this fork and publishes the result as a workflow artifact.

The repository already contains the Electron packaging scripts and `electron-builder` configuration needed to create a Windows NSIS installer. What is missing is the automation layer that runs those steps on GitHub-hosted Windows runners and exposes the generated installer in a way that matches the existing CI experience.

The first version is intentionally Windows-only. Linux and macOS packaging are out of scope for this change.

## Current Behavior

### Relevant Files

- `.github/workflows/tests.yml`
- `.github/actions/common/setup-node-deps/action.yml`
- `package.json`
- `packages/bruno-electron/package.json`
- `packages/bruno-electron/electron-builder-config.js`
- `scripts/build-electron.sh`

### Existing Packaging Support

- Root scripts already provide `build:electron:win`.
- The Electron workspace already provides `dist:win`.
- `electron-builder` is already configured to create an NSIS installer for `x64` and `arm64`.

### Missing Pieces

- There is no GitHub Actions workflow that runs the Windows packaging path.
- There is no artifact upload step for desktop installers.
- There is no tag-triggered path that attaches Windows build output to a GitHub Release.

## Goals

- Build the Windows desktop installer on GitHub Actions using the existing packaging scripts.
- Support manual runs through `workflow_dispatch`.
- Support release-style runs on `v*` tags.
- Upload the generated installer as a workflow artifact on every successful build.
- Attach the Windows artifacts to an existing GitHub Release when the workflow is triggered by a tag.

## Non-Goals

- Adding Linux or macOS packaging.
- Adding code signing for Windows installers.
- Changing the current Electron packaging targets or artifact naming rules.
- Refactoring the broader CI workflow layout beyond what the Windows build needs.

## Proposed Design

### Workflow Shape

Add a dedicated workflow, `desktop-build-windows.yml`, instead of extending the existing test workflows.

This keeps packaging concerns separate from test execution and makes rerunning installer builds simpler.

The workflow will trigger on:

- `workflow_dispatch`
- `push` for tags matching `v*`

### Build Job

Use a single `windows-latest` job that:

1. checks out the repository
2. reuses the shared Node dependency setup action
3. builds the web app with `npm run build:web`
4. builds the Windows Electron installer with `npm run build:electron`
5. uploads all generated Windows artifacts from `packages/bruno-electron/out`

The workflow should not call `scripts/build-electron.sh` or the root `build:electron:win` wrapper, because both paths rely on the Unix shell script. The root `build:electron` script is the Windows-compatible entrypoint for this repository because it uses the Node-based `scripts/build-electron.js` helper to dispatch to `dist:win`.

### Artifact Strategy

Upload only the Windows packaging outputs needed by downstream users:

- `.exe`
- `.yml`
- blockmap files if present

The artifact name should include the Git ref context so repeated runs stay easy to identify, for example `bruno-windows-build-<run_number>`.

### Release Upload Behavior

For tag-triggered runs, add a second step that uploads the generated files to the GitHub Release associated with that tag.

The workflow should not create releases by itself. Instead, it should assume the tag corresponds to an existing release and upload assets to it. If no release exists, that step may fail clearly.

This keeps the initial workflow small and avoids bundling release creation policy into the first Windows packaging pass.

### Signing Policy

Windows signing remains disabled.

The generated installer will therefore be unsigned, which is acceptable for this first iteration and compatible with the current `electron-builder` config (`sign: null`).

No new secrets are required for the Windows-only workflow.

## Failure Handling

- If dependency setup fails, the workflow fails before any packaging work begins.
- If `build:web` fails, the workflow stops before Electron packaging.
- If the Electron packaging step fails, no release upload is attempted.
- Artifact upload should run only after a successful build.
- Release asset upload should run only for tag-triggered executions.

## Testing Strategy

### Local Verification

Validate the workflow file statically and confirm the command sequence matches the repository's existing build scripts.

### CI Verification

Use `workflow_dispatch` to run the workflow once on the branch after merge. Success criteria:

- the workflow finishes on `windows-latest`
- a Windows installer artifact is uploaded
- the artifact contents come from `packages/bruno-electron/out`

For tag validation:

- push a temporary `v*` tag on a test branch or repository context
- confirm the release upload step attaches the Windows installer assets to the corresponding GitHub Release

## Follow-Up Work

- Add Linux desktop packaging workflow parity.
- Add macOS packaging with optional signing/notarization.
- Introduce a multi-platform release workflow once all single-platform jobs are stable.
