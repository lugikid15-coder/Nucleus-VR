# NUCLEUS VR changelog

## v0.1.11

### Changed

- Switched the Calibration Hangar to a charcoal and gray palette with neutral lighting.
- Used lighter gray for floor markers, signs, and active controls so they stand out against the dark surfaces.

## v0.1.10

### Changed

- Flattened the gorilla's face and tucked its nose into the facial contour. The eyes sit in recessed sockets, and the mouth has a modeled interior.

## v0.1.9

### Changed

- Rebuilt the mouth as a recessed cavity connected to the head. The jaw opens it without raised lip shapes.
- Seated the eyes inside shaped sockets in the face.

## v0.1.8

### Changed

- Gave the joined gorilla a friendlier original face with large bright eyes, a warm muzzle, and a simpler animated mouth.

## v0.1.7

### Changed

- Connected the player’s visible skin through the neck, shoulders, arms, and hands.
- Simplified the face with an original rounded brow, muzzle, and eyes.

### Fixed

- Kept wound meshes on solid sections of skin so they follow the player when connected joints bend.

## v0.1.6

### Changed

- Rebuilt the gorilla with natural proportions, a textured coat, and sculpted facial features.
- Improved the lab and workshop specimens with shaped muscle, textured skin, irregular cuts, bone fractures, and distinct organ damage.
- Added directional blood droplets and surface marks with bounds for Quest.

### Added

- Host-validated combat wounds appear on the player’s head, torso, and arms. They follow the moving model and clear as the player heals.
- The gore setting applies to the player and specimens across sessions and saves on the device.

## v0.1.5

### Changed

- Rebuilt the Calibration Hangar, anatomy lab, workshop, briefing room, research sectors, hunt arenas, and staff lounge around distinct lighting, painted alloy, equipment housings, and route markings.
- Gave players and creatures new original models and restyled the in-world terminal and desktop menu.
- Enabled per-pixel lighting for up to two local lights while batching static room detail by material.

### Fixed

- Aligned the first tracked headset pose with the spawn and preserved the floor-relative height across XR tracking changes and resets.
- Restored gravity when passive hand contact stops driving movement. Deliberate pushes and held grips still support climbing.

## v0.1.4

### Added

- Added a Quest staff review room in the Calibration Bay. A configured Meta verifier checks FreshGrassGames and CarHack77 by their app account IDs.
- Added host-side controls for pose speed, interaction distance and rate, traffic from invalid senders, and admission capacity. The host supplies the destination for online calibration resets.

### Changed

- Set the studio name to FreshGrassGames.
- Changed the Quest package name to `com.freshgrassgames.nucleusvr`.

### Removed

- Disabled the default Unity splash screen and logo.

## v0.1.3

### Added

- **Normal Mode** opens six connected facility sectors with climbable routes, five original monsters, blackouts, containment alerts, and eight secrets. Players share puzzle progress, and earned discoveries are saved on each device.
- **Be the Monster** adds Backrooms, Factory, and Mines, with map voting, rotating monster selection, timed rounds, and survivor objectives. The monster can strike, grab with both hands, and throw. Solo practice lets players learn the routes.
- **Physics Sandbox** adds spawnable specimens, grabbable practice props, gravity and idle-motion controls, and a reset pad. The anatomy lab and Sandbox offer four gore settings, from Off to High.
- **Online Multiplayer** adds public Quick Join, invite-only rooms, and six-character room codes. Unity Lobby and Relay require a configured Unity Cloud project.

### Changed

- Updated the development project and current Quest build to Unity 6000.6.10f1.

### Fixed

- Removed the legacy VR module and updated Input System, XR, the render pipeline, and networking dependencies for Unity 6.6.
- Fixed a Lobby player type name collision and added the Collections assembly reference required by Netcode.
- Fixed the ambiguous `SessionState` reference that could stop Unity from compiling the multiplayer Play Mode tests.
- Players joining an active room receive its mode, objectives, and round state. Anatomy specimens request an up-to-date snapshot when they appear.
- Mode changes and respawns clear held objects and stale hand poses. A survivor grab ends if the monster loses tracking or the round ends.

### Removed

- Removed manual IPv4 entry from the player menus. Public matchmaking and room codes are available in the new online menu. Direct transport remains available for development and tests.

## v0.1.2

### Added

- Added a Windows launcher for opening NUCLEUS VR in Unity 6000.0.72f1. It supports custom Editor paths and provides `--check` and `--install` options.

### Fixed

- Added an early check for missing Editor reference assemblies, including the `unity-4.8-api\Facades` folder. The launcher identifies an incomplete Unity installation before opening the project.

### Removed

- None recorded.

## v0.1.1

### Added

- Added Grip and Slip benches to practice moving on surfaces with different traction.
- Added spatial tap sounds for hand contact and configurable surface slip.

### Fixed

- Fully slippery walls stop the hand from penetrating the surface and release the player's weight. Moving a hand past the edge releases the old contact point.
- Updated the Unity layer settings format and wrote empty slots explicitly to address the `TagManager.asset` import error.

### Removed

- Replaced the third finger on each gorilla hand with an opposable thumb. Each hand has two animated fingers and one thumb.

## v0.1.0

### Added

- Introduced the Calibration Bay with a timed checkpoint course, reset controls, and grabbable equipment cases.
- Added Quest hand-driven movement, wall climbing, crouching, and snap or smooth turning, plus desktop mouse controls.
- Added the original tracked gorilla avatar with animated hands and jaw, and direct IPv4 multiplayer with head and hand synchronization for up to 10 players.

### Fixed

- Initial version.

### Removed

- None recorded.
