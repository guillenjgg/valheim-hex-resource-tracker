# Changelog

## v1.6.4

### Changed
- Compiled against Valheim `v1.0.32`

## v1.6.3

### Creatures

- Lox are now tracked.

### Locations

- Fuling Totems are now tracked under Locations.

### Resources and deposits

- Beehives are now tracked.
- Tin deposits tracked.
- Tar pits tracked.

### Map overlay

- Resources are grouped by biome.
- Each section can be collapsed or expanded.
- Added Expand All and Collapse All buttons.
- Collapsed sections are remembered between sessions.
- Adjusted Tin and Fuling Totem icon sizes.

### Configuration

- Renamed and moved settings migrate automatically.
- Existing preferences and custom labels are preserved.

## v1.6.2

### Added
- Memorial Site tracking and location toggles in the map overlay.
- Charred Fortress tracking in the Ashlands.
- Castle and runestone icons for Charred Fortresses and Memorial Sites.
- Customizable location labels and a Hide Location Labels setting.
- Find Nearest Memorial Site button for single player and world hosts.

### Changed

- Larger search button with a gold border and hover/pressed states.
- Discovered and searched location pins now save with the character’s map.
- Compiled against Valheim v1.0.21.
- Updated BepInEx dependency to `denikson-BepInExPack_Valheim-5.4.2360`.

### Fixed

- Apply label changes to cached pins even when their world objects are unloaded.
- Apply label settings to recognized saved dungeon and location pins on world entry.
- Preserve pin identity when saving hidden or customized labels.

## v1.6.1

### Added

- Oat seed and Poteitr seed tracking.

## v1.6.0

### Added

- Deer, boar, and hare tracking.
- Collapse button for the map overlay.

### Changed

- Split the overlay into columns.
- Compiled against Valheim v1.0.20.
- Updated BepInEx dependency to `denikson-BepInExPack_Valheim-5.4.2351`.

## v1.5.0

### Added

- Customizable dungeon and deposit labels, with hide settings and immediate updates.

### Improved

- Dungeon pin tracking and handling of existing pins.

## v1.4.0

### Added

- Range Scanner mode with a configurable range of 50–2000 meters.
- Dragon egg and Mountain chest onion seed tracking.
- Larger onion seed icons with a gold border.

### Improved

- Immediate pin updates when changing tracking modes or range.
- Copper, silver, giant skull, and flametal tracking.

## v1.3.0

### Added

- Deep North support: lingonberries, kale seeds, Morkhalla, and Winding Tunnels.

## v1.2.1

### Changed

- Updated for Valheim 1.0.

## v1.2.0

### Added

- Burial Chamber, Sunken Crypt, Frost Cave, and Infested Mine tracking.
- Dungeon toggles in the overlay and configuration.

### Changed

- Renamed the overlay to Map Tracking and separated resources from dungeons.

## v1.1.0

### Added

- Ore deposit, giant skull, and Ashlands resource tracking.

## v1.0.0

- Initial release.
