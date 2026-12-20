# RepoFlow Desktop

This folder is a standalone Windows desktop project for RepoFlow.

The desktop app has its own local copy of the code it needs from the VS Code extension:

- `src/core`
- `src/application`
- `src/infrastructure/git`
- `src/shared`
- `src/renderer`
- `src/presentation/webview/GitGraphUtils.ts`

It should not import from the repository root `src` or `webview` folders. That keeps the VS Code extension and the desktop app separable.

## Current Shape

```text
apps/desktop/
  media/
  esbuild.mjs
  package.json
  src/
    application/
    core/
    infrastructure/
    main/
    preload/
    presentation/
    renderer/
    shared/
```

The desktop app replaces the VS Code webview host with Electron IPC:

```text
React UI -> window.repoFlow.postMessage -> preload -> ipcMain -> DesktopMessageController
DesktopMessageController -> BrowserWindow.webContents.send -> preload -> window message -> React UI
```

## Run Locally

From this folder:

```powershell
npm install
npm run start
```

To open repositories from the CLI in development:

```powershell
npm run start -- "C:\path\to\repo-a" "C:\path\to\repo-b"
```

You can also pass explicit flags:

```powershell
npm run start -- --repo "C:\path\to\repo-a" --repo "C:\path\to\repo-b"
```

For the packaged app:

```powershell
"C:\Program Files\RepoFlow\RepoFlow.exe" "C:\path\to\repo-a" "C:\path\to\repo-b"
```

If RepoFlow is already open, running the executable again with repository paths will focus the existing window and add the repositories as new tabs.

To register the `repoflow` command globally in your user profile during development:

```powershell
npm link
```

After that, you can run:

```powershell
repoflow "C:\path\to\repo-a" "C:\path\to\repo-b"
```

On Windows, the linked `repoflow` launcher now starts RepoFlow detached from the current terminal, so closing PowerShell after launch does not close the app.

For packaged Windows installs, the app writes `repoflow.cmd` and `repoflow.ps1` into `%AppData%\npm` on first launch. If you previously used `npm link` and the shim is stale, launch RepoFlow once after installing so the built-in launcher replaces it.

To force a repository on startup via environment variable:

```powershell
$env:REPOFLOW_REPO="C:\path\to\repo"
npm run start
```

If no repository path is provided, the app opens normally and you can choose a repository from the UI.

## Build For Windows

```powershell
npm run dist:win
```

If you want a direct PowerShell entrypoint without relying on `npm`, use:

```powershell
.\scripts\build-installer.ps1
```

Output goes to:

```text
apps/desktop/release/
```

The installer artifact is generated as:

```text
RepoFlow-Setup-<version>.exe
```

## Build for MacOS

**Apple Silicon (ARM64 processor)**

```sh
npm run dist:mac
# the build will be available at `./release/RepoFlow-VER-arm64.dmg`
```

**Intel Architecture (x64 processor)**

```sh
npm run dist:macx64
# the build will be available at `./release/RepoFlow-VER.dmg`
```

## Already Wired

- Git graph loading
- commit selection and commit details
- filtering and load more
- stage / unstage / discard
- conflict workflow with per-file open and mark-resolved actions, then continue or abort the in-progress operation
- fetch / pull / push
- upstream divergence counts with direct pull/push actions and a one-click comparison of the current branch against its upstream
- checkout / cherry-pick / revert / drop / merge / rebase actions
- interactive rebase planner with commit reordering, squash, fixup, reword, edit, drop, and a live history preview
  - Reword replaces the selected commit message; Edit pauses the rebase so you can amend the commit and continue from the repository status banner.
  - Review file changes side by side, run a conflict preflight in a disposable worktree, and restore the saved pre-rebase history from the repository banner.
  - Active replays show their current commit and progress; conflict preflight identifies the first conflicting commit and files.
- stashes
- worktrees
- repo settings
- PR URL opening
- file opening through the OS
- clipboard actions

## Still Marked As Migration Points

These were VS Code prompts or VS Code-native surfaces and now need desktop UI:

- create branch prompt
- commit message prompt
- reset mode picker
- native diff view

Recommended next step: add React modals for branch creation, commit, and reset, then add a desktop diff panel using Monaco Editor.
