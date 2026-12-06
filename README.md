# Development builds

Download the latest development version of the game from GitHub Actions. These builds are not stable releases.

[**Open development builds**](https://github.com/Benno111-Internal-Projects/Game/actions/workflows/gamebuild.yml)

[Latest successful workflow run](https://github.com/Benno111-Internal-Projects/Game/actions/workflows/gamebuild.yml?query=is%3Asuccess) · [All runs](https://github.com/Benno111-Internal-Projects/Game/actions)

## Quick downloads

Open a build run and select **Summary**. Each platform job (Windows, Linux, Android, iOS) publishes its own **development build** Markdown download table as soon as that job completes. There is no need to wait for other platforms. Failed jobs identify unavailable packages while retaining links for any successful uploads. Linux also publishes the campaign level and world packs.

| Platform | Package | Artifact name |
| --- | --- | --- |
| Windows x64 | Portable executable and assets | `benno111-engene-windows` |
| Windows x64 | Installer | `benno111-engene-windows-installer` |
| Linux | Portable tar.gz | `benno111-engene-linux` |
| Linux | Installer tar.gz | `benno111-engene-linux-installer` |
| Android | Debug APK | `benno111-engene-android` |
| iOS | Unsigned device IPA | `benno111-engene-ios` |
| Campaign levels | Level files | `dorfplatformer-level-pack` |
| Campaign worlds | World files | `dorfplatformer-world-pack` |

GitHub requires sign-in for artifact downloads. Artifacts expire under the repository retention policy. Extract the downloaded ZIP first. The unsigned iOS IPA requires signing before installation.

## Download with GitHub CLI

After authenticating with `gh auth login`, download an artifact by name from a recent available run:

```sh
gh run download --repo Benno111-Internal-Projects/Game --name benno111-engene-windows
```

For a specific run, first find the run ID:

```sh
gh run list --repo Benno111-Internal-Projects/Game --workflow gamebuild.yml
gh run download RUN_ID --repo Benno111-Internal-Projects/Game --name benno111-engene-android
```

## Build a specific revision

Open **Actions → Game build → Run workflow** and specify the desired game and engine branches, tags, or full 40-character commit SHAs. Both default to their respective main branches. The summary records the resolved source revisions.

