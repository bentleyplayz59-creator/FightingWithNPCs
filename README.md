# Fighting With NPCs — Stardew Valley 1.6 Port

<p align="center">
  <img src="https://img.shields.io/badge/BentleyPlayz-Port%20Maintainer-8B5CF6?style=for-the-badge" alt="BentleyPlayz port maintainer" />
  <img src="https://img.shields.io/badge/Stardew%20Valley-1.6-2EA44F?style=for-the-badge" alt="Stardew Valley 1.6" />
  <img src="https://img.shields.io/badge/SMAPI-4.x-2563EB?style=for-the-badge" alt="SMAPI 4.x" />
  <img src="https://img.shields.io/github/actions/workflow/status/bentleyplayz59-creator/FightingWithNPCs/build.yml?branch=main&style=for-the-badge&label=build" alt="Build status" />
</p>

<p align="center">
  <a href="https://nightly.link/bentleyplayz59-creator/FightingWithNPCs/workflows/build/main/FightingWithNPCs.zip"><img src="https://img.shields.io/badge/DOWNLOAD-Latest%20Build-16A34A?style=for-the-badge&logo=githubactions" alt="Download latest successful build artifact" /></a>
  <a href="https://github.com/bentleyplayz59-creator/FightingWithNPCs/releases"><img src="https://img.shields.io/badge/RELEASES-Downloads-7C3AED?style=for-the-badge&logo=github" alt="Releases" /></a>
  &nbsp; <a href="https://discord.gg/g88sJZpdq9">Discord Support</a>
</p>

Port of EduAnttunes' *Fighting With NPCs* v1.2.0 (Nexus 5865) to Stardew Valley 1.6 / SMAPI 4.
Swing a Scythe or Golden Scythe near Lewis, Pierre or Pam and they end up in the Hospital.
Behavior is unchanged except the 1.6 API updates (AssetRequested instead of IAssetLoader,
`Position`/`Name` properties, string item IDs; Iridium Scythe also counts).

## Download and install

The current version is published as an **experimental prerelease** on the [GitHub Releases page](https://github.com/bentleyplayz59-creator/FightingWithNPCs/releases). Download the ZIP asset and extract the `FightingWithNPCs/` folder directly into your SMAPI `Mods/` directory. Back up your save before testing. The release compiles in CI, but in-game behavior and Android compatibility have not yet been verified.

## Build on GitHub Actions
Push to `main`/`master` or run the workflow manually. `Pathoschild/SMAPI-ModBuildWorkflow/add-build-environment@v1`
supplies the game/SMAPI reference assemblies, so no game files are needed. The mod zip is written to `_releases/`
and uploaded by `upload-release-artifacts@v1`.

## Build locally
`dotnet build FightingWithNPCs.csproj -c Release` (needs a Stardew Valley install, or the same reference assemblies).
Auto-deploy to `Mods/` is disabled in `Directory.Build.props`.

**Testing status:** The versioned release compiles successfully in GitHub Actions. In-game behavior and Android compatibility have not yet been verified, so this is published as a prerelease for testing.


## Support

For help, join the [BentleyPlayz Discord Support Server](https://discord.gg/g88sJZpdq9). This is a community port; original mod credit remains with EduAnttunes.
