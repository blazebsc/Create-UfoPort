# Changelog

All notable changes to Create-UfoPort are documented here.

## [0.9.5] - MC 1.21-1.21.1

- Fix: processing recipes with output ids that don't resolve to an item (e.g. fluids from other mods' recipes) no longer crash recipe sync; those outputs are skipped with a warning
- Modrinth publishing via Minotaur (`./gradlew modrinth`)
- CI: build + auto-release on new `mod_version`
- JEI 19.39.x (1.21.1-fabric) for dev recipe viewing
- Compat: Sodium, Indium, Iris, ModMenu, Cobblemon (compileOnly)
- Forge Config API Port 21.1.6 + NightConfig 3.9.0
- Fabric Loader 0.19.3, Fabric API 0.102.0+1.21, Java 21
