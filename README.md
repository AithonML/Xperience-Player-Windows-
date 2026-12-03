# Xperience Music Player (Windows)

A modern, open-source **WinUI 3** music player for Windows 11/10 (x64) featuring Liquid Glass HLSL shaders, 60 FPS Win2D GPU visualizers, local music library management, YouTube Music streaming, synchronized lyrics, animated album canvas artwork, custom `.xviz.json` visualizers, Windows 11 Widgets, and offline downloads.

## Download

Official Windows x64 MSIX installers are published on **[GitHub Releases](https://github.com/AithonML/Xperience-Player-Windows-/releases)** with SHA-256 verification (`SHA256SUMS.txt`). While we work on certificates, please use the .exe versions.

### Code Signing Policy

Free code signing provided by [SignPath.io](https://signpath.io/), using a certificate by [SignPath Foundation](https://signpath.org/).--(Not available yet)--

- **Maintainers / Reviewers**: [AithonML](https://github.com/AithonML)
- **Build System**: Automated builds via [GitHub Actions](./.github/workflows/release-msix.yml)

## Key Features

- **Hybrid Playback**: Play local audio files (MP3, FLAC, M4A/AAC, WAV, OGG) alongside YouTube Music streaming.
- **Liquid Glass UI & GPU Visualizers**: Custom HLSL shaders, Win2D 60 FPS audio visualizers, and dynamic album-cover accent theming.
- **Synchronized Lyrics & Canvas**: Multi-provider synced lyrics (syllable/line-level) and animated motion artwork.
- **Windows 11 Integration**: Windows 11 Widgets Board support, Taskbar thumbnail controls, system volume zero-pause, and responsive layouts.
- **Secure Auto-Updates**: Built-in GitHub Releases updater with streaming SHA-256 checksum verification.

## Building from Source

### Prerequisites

- Windows 10/11 (x64)
- [.NET 8 SDK](https://dotnet.microsoft.com/download/dotnet/8.0)
- Visual Studio 2022+ (or Build Tools) with **Windows App SDK** & **WinUI 3** workload

### Run Tests & Build

```powershell
# Run core unit tests
dotnet test tests/Xperience.Core.Tests/Xperience.Core.Tests.csproj -c Release

# Build Release (x64)
msbuild src/Xperience.App/Xperience.App.csproj /restore /t:Build /p:Configuration=Release /p:Platform=x64 /p:RuntimeIdentifier=win-x64
```

## Privacy

See [PRIVACY.md](./PRIVACY.md) for details on local data storage and third-party API requests.

## License

This project is licensed under the **GNU General Public License v3.0 (GPL-3.0)** — see the [LICENSE](./LICENSE) file for details.
