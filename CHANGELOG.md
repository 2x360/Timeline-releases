# Timeline 1.0.0-rc2

Replay now keeps the live server connection active during playback. The F7 Hub can also show changelogs and install new Timeline releases when you exit Minecraft.

## Multiplayer playback

- Timeline keeps sending normal idle tick and position updates while replay is playing or paused.
- Teleports, knockback, respawns and server configuration changes return you to live play so Minecraft can handle them promptly. These events may interrupt exports.
- Your player remains in the world. Normal server AFK rules and damage still apply.

## Updates

- Install RC2 manually once. Older versions do not include the updater.
- Timeline checks for compatible public releases at startup and every five minutes. Open F7 for the changelog and choose **Install on exit**.
- **Settings → About** includes automatic installation, manual checks and an option to turn checks off. Automatic installation includes release candidates and is off by default.
- The updater verifies the publisher, checksum and mod metadata, then swaps the JAR after exit and keeps a backup. Restart Minecraft to load the new version.

## Installation

Use Fabric Loader and Fabric API. Download one JAR matching your Minecraft version. The 26.1.2 build also supports 26.1 and 26.1.1. Remove older Timeline JARs before installing manually.

© 2026 2x360 (Kiyne), lwkSlick and respective rights holders. All rights reserved.

