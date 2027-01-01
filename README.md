# My Anime 3 3.7.2.999 for MediaPortal 1.39

## Original project

- Original repository: https://github.com/ShokoAnime/MyAnime3
- Original author(s): ShokoAnime team
- Licence: The original upstream licenses apply (see the upstream repository; no standalone licence file was detected).
- This repository is an unofficial MediaPortal 1.39 port maintained by the
  Mediaportal-Plugin-Team. All credit for the original work remains with its authors.

Port of My Anime 3 (ShokoAnime/MyAnime3, commit 514f2da, version 3.7.2) to MediaPortal 1.39 / .NET Framework 4.7.2. Source was built from the GitHub repository with the pinned Shoko.Commons and Shoko.Models submodules.

| Item | Value |
|---|---|
| Version | 3.7.2.999 |
| Package | `MyAnime3-3.7.2.999.mpe1` |
| Target | AnyCPU, .NET 4.7.2, MediaPortal 1.39 |
| Build | 0 errors (dotnet build with net472 reference assemblies; original post-build merge replaced by packaged support DLLs and a local assembly resolver) |
| Runtime | x64 loads `Anime3.dll` 3.7.2.999, initializes window 6101 and Titan skin; without a running Shoko server the page reports the connection failure to `http://127.0.0.1:8111/` instead of failing to load dependencies |
| Extension GUID | `3d1787e3-d584-4e62-8530-cc79716c63dc` |

## Requirements and notes
- Requires a running Shoko Server (legacy Shoko v3/v4 server with the Nancy REST API on `http://127.0.0.1:8111/`). My Anime 3 cannot display a collection without Shoko.
- Bundles the upstream skins and support DLLs; a local `AssemblyResolve` handler in `MainWindow` loads dependency DLLs from the plugin directory to avoid MediaPortal-wide Newtonsoft binding conflicts.
- Shoko/TVDB v1 services are external dependencies and are not bundled.
