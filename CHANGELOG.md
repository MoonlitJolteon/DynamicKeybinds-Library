# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.1.3.3] - 2026-12-13

### Fixed
- Keys registered without an action no longer have their presses consumed, so the owning mod can read them

## [0.1.3.2] - 2026-11-24

### Fixed
- Non-keyboard keybinds don't break anymore.. How the developer with a side-button mouse forgot to account for mouse button bindings, I have no clue

## [0.1.3.1] - 2026-11-22

### Fixed
- Startup crash when used with Essential: the keybind sorting mixin no longer overwrites `KeyMapping.compareTo`, so other mods can inject into it

## [0.1.3] - 2026-11-20

### Added
- Minecraft 1.21.1 support for Fabric and NeoForge (1.21.1 builds are versioned `0.1.3+1.21.1`)
- TooManyKeybinds compatibility: dynamic keybinds now show up in its menu (optional, no dependency)

### Fixed
- Temporary rebinds made by other mods (e.g. TooManyKeybinds) were saved to the server; rebinds now only sync when the Controls screen closes
- Server sync replaced keybind objects instead of updating them, leaving other mods holding stale references

## [0.1.2] - 2026-04-14

### Added
- Server-side functions for adding/removing keybinds

## [0.1.1] - 2026-04-14

### Fixed
- Accidentally tried to access the keybinds registry from dedicated server... this doesn't work, fixed that <3

## [0.1.0] - 2026-03-28

### Added
- CurseForge id
- Changelog parsing for gradle tasks
- DisplaySpec for determining how dynamic keybinds are displayed
- registerDynamicKey(..., DisplaySpec) overload

### Changed
- Moved mixins into common code

### Known Issues
- Keybinds menu adjusts it's width based on internal keyID rather than displayed labels for dynamic keybinds

## [0.0.3] - 2026-03-25

### Added
- Modrinth project ID
- Networked registry abstraction
- Command helpers
- unregister by id functiom

### Changed
- Unified Fabric/Forge command path and syncing

### Fixed
- Field reflection works if the mod using the library uses mojmaps now
- Redundant update packet after adding keybind
- Registering/Unregistering keybinds actually syncs now instead of needing manual networking calls

### Removed
- Testing functions from when this was just a POC

## [0.0.2] - 2026-03-25

### Added
- Changelog file

### Changed
- All NBT files are now stored compressed

### Fixed
- Client keybind state is now actually handled in memory and no longer saved locally from early testing.
- Default `/dynamickey add` action payload handling fixed in Forge command flow.

## [0.0.1] - 2026-03-23

### Added
- Initial release of DynamicKeybinds for Minecraft 1.20.1.

[Unreleased]: https://github.com/munebase/dynamickeybinds/compare/v0.1.0...HEAD
[0.1.1]: https://github.com/munebase/dynamickeybinds/releases/tag/v0.1.1
[0.1.0]: https://github.com/munebase/dynamickeybinds/releases/tag/v0.1.0
[0.0.3]: https://github.com/munebase/dynamickeybinds/releases/tag/v0.0.3
[0.0.2]: https://github.com/munebase/dynamickeybinds/releases/tag/v0.0.2
[0.0.1]: https://github.com/munebase/dynamickeybinds/releases/tag/v0.0.1