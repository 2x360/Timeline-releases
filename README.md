# Timeline

**Save the fight now. Choose the camera later.**

Timeline is a client-side replay recorder and video editor for Minecraft Java Edition. Press **F9** after a close fight to keep the last minute. Watch it back through your own eyes, pick your opponent from the player list, or fly alongside the hit to see exactly where the knockback took you.

One recording can give you a first-person highlight, a slow-motion breakdown and a vertical short. You can make all three inside Minecraft, even if you never moved the camera during the match.

**[Download Timeline 1.0.0-rc8](https://github.com/2x360/Timeline-releases/releases/tag/v1.0.0-rc8)** · [All releases](https://github.com/2x360/Timeline-releases/releases)

[First clip](#your-first-clip) · [Screenshots](#inside-timeline) · [Install](#install) · [Capture](#capture) · [Audio](#audio-and-voice-chat) · [Replay](#replay) · [Edit](#edit) · [Export](#export) · [Files](#files-and-projects) · [FAQ](#common-questions)

![Timeline replay player showing the camera selector, audio mixer and export controls](assets/screenshots/player.png)

## Why use Timeline?

**Play with the settings that give you the best FPS. Render with the settings that give you the best shot.** You can play a match with shaders off and the full HUD visible, then export the winning hit in 4K with shaders, a clean frame and a moving camera.

A traditional clipping app like Medal saves video frames. Timeline saves the world updates Minecraft received, your movement, aim and selected audio. Minecraft draws the scene again when you replay it.

| | Traditional video clipping | Timeline |
| --- | --- | --- |
| **Gameplay performance** | Captures and encodes video while you play, often using a hardware encoder | Defers video rendering and encoding until export. During play, the mod buffers game data and selected audio |
| **Storage** | Video size grows with bitrate and duration | Keep compact replay files and render only the highlights you want to share |
| **Post-capture control** | Slow down, crop or edit the recorded view | Step through a hit tick by tick, switch to your opponent’s perspective or fly around the fight |
| **Frame rate and resolution** | The original video limits the detail and distinct frames available to edit | Render at a different resolution and frame rate from gameplay, with settings up to 7680 × 4320 and 480 FPS¹ |
| **Visuals** | The video preserves the graphics settings used during play | Switch shaders and resource packs before rendering. Adjust motion blur and frame blending for the final video |
| **Framing** | Visible HUD elements and the original field of view are part of the image | Hide overlays, change FOV, move the camera and compose a 9:16 shot around the action |
| **Footprint** | Uses a separate capture app or driver overlay | Capture, replay and edit inside Minecraft. No separate recorder needs to run in the background. Video export uses FFmpeg |

¹ These are separate configuration limits. Practical combinations depend on hardware, memory and encoder support. Recording still uses CPU and memory, and the effect on gameplay FPS varies by system and scene.

### How much space can a replay save?

One **13.4-second** Minecraft 1.21.11 test recording in a simple singleplayer world used **206 KB** before export. For the same duration, video at **10 Mbps** would use about **16.8 MB** (81× the replay size), and **40 Mbps** would use about **67 MB** (325×).

Those video sizes are bitrate estimates, excluding audio and container overhead. This example illustrates how a replay can be hundreds of times smaller than high-bitrate video. Busy servers, new chunks and recorded audio can make replay files much larger. The finished video still takes up space.

**When to use Medal instead.** If you want a ready-to-share video, a webcam overlay, desktop footage or one recorder for multiple games, a video recorder is a good fit. Medal also supports [saving recent gameplay](https://support.medal.tv/support/solutions/articles/48001157618) and [separate audio tracks](https://support.medal.tv/support/solutions/articles/48000922091-my-clips-don-t-have-sound-). Timeline’s biggest advantage is the freedom to direct the scene afterward.

**What a replay can recover.** Timeline can show only the chunks, entities and events available to your client. A spectator view reconstructs another player’s perspective from that data. Their exact screen, private inventory and inputs are unavailable. Rendering at a higher frame rate can smooth camera motion, but it cannot recover events the server never sent.

## Your first clip

1. **Play normally.** With recording enabled, Timeline keeps a rolling minute of gameplay in memory by default. No server installation or spectator permissions are needed.
2. **Press F9** after the moment you want to keep. Optionally, tap **F8** during the action to mark a moment before you save.
3. **Open F7 → Library** and double-click the clip. Press **Space** to pause, then **2** to fly around or **3** to choose a player.
4. **Press I** where the highlight should begin and **O** where it should end. Press **L** to loop the selection while you check your timing.
5. **Press X** to preview the result. Choose H.264 for a widely compatible video and start the export. For cuts, text or music, press **Ctrl+E** during replay to create a project.

## Inside Timeline

Captured in Minecraft 1.21.11 with Timeline RC5. Select any screenshot to see the controls at full size.

| Welcome | Library |
| --- | --- |
| ![Welcome tour](assets/screenshots/welcome.png) | ![Clip library with filters and thumbnail previews](assets/screenshots/library.png) |

| Playback shortcuts | Recording settings |
| --- | --- |
| ![Playback shortcuts and key bindings](assets/screenshots/shortcuts.png) | ![Recording settings and replay buffer](assets/screenshots/settings.png) |

## Install

Choose one Fabric build for Minecraft Java Edition. These links download RC8 directly from [GitHub Releases](https://github.com/2x360/Timeline-releases/releases/tag/v1.0.0-rc8).

| Minecraft | Timeline build | Java |
| --- | --- | --- |
| 1.21.11 | [Download for 1.21.11](https://github.com/2x360/Timeline-releases/releases/download/v1.0.0-rc8/timeline-1.0.0-rc8%2B1.21.11.jar) | 21 |
| 26.1, 26.1.1, 26.1.2 | [Download for 26.1.2](https://github.com/2x360/Timeline-releases/releases/download/v1.0.0-rc8/timeline-1.0.0-rc8%2B26.1.2.jar) | 25 |
| 26.2 | [Download for 26.2](https://github.com/2x360/Timeline-releases/releases/download/v1.0.0-rc8/timeline-1.0.0-rc8%2B26.2.jar) | 25 |
| 26.3 | [Download for 26.3](https://github.com/2x360/Timeline-releases/releases/download/v1.0.0-rc8/timeline-1.0.0-rc8%2B26.3.jar) | 25 |

1. Install [Fabric Loader](https://fabricmc.net/use/installer/) for your Minecraft version.
2. Place [Fabric API](https://modrinth.com/mod/fabric-api) and the matching Timeline JAR in your instance’s `mods` folder. Remove any older Timeline JAR first.
3. Launch Minecraft with Fabric. Press **F7** to open the Hub and choose your recording and audio settings.

Timeline works in singleplayer and multiplayer without a server-side installation. [Mod Menu](https://modrinth.com/mod/modmenu) adds another way to open the Hub.

**For video export**, install [FFmpeg](https://ffmpeg.org/download.html) and select its executable in Settings or add it to your system `PATH`. On Windows, Timeline can download FFmpeg for you. PNG sequence export works without FFmpeg.

### Make it yours

The welcome tour lets you change shortcuts directly. If a key is already taken, you can swap bindings. Revisit **Settings → Hotkeys** at any time. Under **Appearance**, choose an accent colour, set the interface size or enable **Reduce motion**.

### Updates

Automatic installation includes release candidates. If your launcher manages the modpack, follow its update instructions.

Timeline checks [public GitHub releases](https://github.com/2x360/Timeline-releases/releases) at startup and every five minutes. The F7 Hub shows the changelog for the newest build that matches your Minecraft version. Choose **Install on exit**, wait for verification, then quit Minecraft normally and restart. Under **Settings → About**, you can enable automatic installation, disable checks or check now.

<details>
<summary>Update checks, filenames and rollback</summary>

The updater requires a standalone Timeline JAR in the instance’s `mods` folder. It checks the publisher, release checksum, mod ID and version. Check **About** for the loaded version. Updaters through RC8 kept the old filename even after a successful update. Newer updaters use the release filename and keep the previous file as `.jar.bak`. To roll back, close Minecraft, move the active Timeline JAR out of `mods`, then remove the final `.bak` from the backup you want to restore.

</details>

## Capture

When you enter a world, Timeline keeps the last **60 seconds** of gameplay in memory by default. Set your clip length, history and memory limit under **Settings → Recording**.

| Default key | Action |
| --- | --- |
| **F7** | Open the Hub to browse clips, projects and exports |
| **F8** | Mark a moment to find it quickly in replay |
| **F9** | Save the most recent gameplay as a clip |
| **F10** | Start or stop a continuous recording |

In the Hub, hover over **Replay buffer** to reveal the recording switch. Hover over the bar below it to see memory usage and the last save.

For a full match, press **F10** once at the start and again at the end. Include a few seconds from before the keypress with pre-roll, or split long sessions into multiple files. **F9** still works during a continuous recording, so you can save individual highlights as you play.

### Find a recording

The Library shows each clip with a thumbnail when thumbnails are enabled. Filter by **Favorites**, **Highlights**, or recording source. The Highlights filter finds clips with automatic event markers. Use the **…** menu or right-click a clip to rename it, mark it as a favorite or open its folder. Select several clips to export together. Use **Select all** to select the clips that match a search or filter. Click it again to deselect those clips. Deleted clips stay in the trash for seven days by default.

### Automatic highlights

Under **Settings → Highlights**, turn on **Automatic highlights**. The master switch and every event start off. Choose player kills, opponent totem pops or a drop to two hearts or less. Your own death and totem pops never trigger a clip. Timeline marks the moment and saves the same rolling buffer as **F9** about a second later. Events within that window share a clip.

<details>
<summary>How Timeline credits kills and totem pops</summary>

Kills and opponent totem pops require a hit credited to you in the previous two seconds. A hit by another player clears that credit. It relies on damage and death information sent by the server. Custom combat plugins and hidden health can affect detection. Use **F9** for moments you want to keep regardless of what the server reports.

</details>

### Audio and voice chat

Set up your inputs **before recording** in **Settings → Voice & audio**. Open the volume dropdown in replay to balance four sources. Drag a slider or click its percentage to type an exact value.

| Source | What you hear |
| --- | --- |
| Minecraft | Game sounds including footsteps, hits and block placement |
| Desktop | System output, including other apps, music and calls |
| Microphone | Your selected input device or the voice you transmit through Simple Voice Chat |
| Voice chat | Other players’ voices received through [Simple Voice Chat](https://modrinth.com/plugin/simple-voice-chat) |

If game sounds echo, turn down the desktop track first. It can contain a second copy of Minecraft audio. Check the mix before sharing, especially if a call was running in the background.

### Hands-free clipping

Voice clipping is off by default. Enable **Settings → Voice & audio → Voice clipping** and say **“Timeline clip that”**. The command saves the same clip as **F9**. To change the phrase, enter one English word in **Wake word** and press **Enter**. For example, choose `Computer` to say “Computer clip that”.

<details>
<summary>Voice recognition, downloads and microphone privacy</summary>

On first use, Timeline downloads the [Vosk engine and small US English model](https://alphacephei.com/vosk/models) (about 67 MB). Voice clipping supports Windows and Linux on x86-64 and macOS on Intel or Apple Silicon. Recognition runs locally on the CPU. Speech stays on your device. The listener stops when you pause the game, enter replay or leave the world.

**Listening and recording are separate settings.** Voice commands use your selected microphone or the system default, even when voice chat is muted or mic recording is off. Under **Settings → Voice & audio**, choose which voices and microphone audio to save. With Simple Voice Chat installed, Timeline captures received voices and uses your outgoing voice chat as the default mic source.

</details>

## Replay

Open **F7 → Library** and double-click a clip or select it and press **Enter**. The player keeps a single row of controls at the top during playback. Pause or move your pointer over that row for key hints. Click the keyboard icon for camera and editing shortcuts, or press **F1** to hide the controls.

You can watch it during a session and return to the live world when you close playback. On multiplayer servers your character remains in the world and can take damage. Timeline keeps the idle connection active and returns to live play for a server teleport, knockback, respawn or configuration change. This can interrupt an export. Server AFK policies still apply.

| Camera | Controls |
| --- | --- |
| **1** · First person | Review your aim, attack timing, inventory and HUD |
| **2** · Free cam | Fly with **WASD**, rise or descend with **E / Q**, hold a mouse button to look and scroll to change speed |
| **3** · Spectate | Choose a player by name with the mouse or use ↑ / ↓ and Enter |

**Spectate** shows the selected player’s held equipment, crosshair, hotbar and available health data. Empty slots may simply be unknown. Servers can hide or change reported health. When no other players are available, Timeline can follow nearby mobs.

Enchantment glints follow playback speed and stop when you pause. Use free cam to review knockback from the side. Timeline captures the recording player’s movement, hurt animation and visible outer skin layers, along with local sounds such as footsteps, landings and block placement.

| Playback | Keys |
| --- | --- |
| Play or pause · Step forward one tick | `Space` · `.` |
| Change speed from 0.1× to 8× | `[` / `]` |
| Jump five seconds · Jump between markers | `←` / `→` · `↑` / `↓` |
| Set start and end · Clear range · Loop | `I` / `O` · `Backspace` · `L` |
| View Options · Toggle interface · Exit replay | `Z` · `F1` · `Esc` |

### Prepare a clip for sharing

Under **Settings → Privacy**, choose whether clips include thumbnails and whether world names or server addresses appear in files. You can also clear permissions for automatic server resource pack downloads.

Press **Z** to hide names or assign aliases, replace skins, hide capes and choose which parts of the HUD, chat, scoreboard and server information appear. Use **Privacy** for a quick setup or type an alias to switch on name replacement. Timeline saves these choices per clip and applies them to the exported video. Choose **Use as default** to reuse them on other clips.

**Share the rendered video for privacy.** The original `.timeline` file retains the data used to reconstruct the scene, including player identities and potentially earlier events from the same world.

## Edit

![Timeline editor with clip, camera and audio tracks and the inspector](assets/screenshots/editor.png)

Choose **Edit** on a Library card or press **Ctrl+E** during playback. Start with a single clip or use **+ Clip** to build a montage. Projects autosave separately, so you can make several edits from the same recording.

A new project shows the clip, camera and audio tracks. Speed, scene, text and marker tracks appear as you use them. Choose **All tracks** to show empty tracks. Click a track label to add an item.

On wider screens, use **Inspector** for preview speed, camera, field of view, HUD and letterbox controls. Select a part or keyframe to see its tools in the second row. Use **>** for more tools. **Fit** shows the full project. **Fold** or **Tab** hides the extra tracks while you trim cuts. Press **Tab** again to bring them back.

For a slow-motion replay of a hit, split the action with **C**, select the part and press **Ctrl+D** to repeat it. Add speed keyframes with **R**, switch to free cam and place camera keyframes with **P** to follow the hit from a second angle.

| Editor action | Keys |
| --- | --- |
| Split · Delete · Move a part | `C` · `Delete` · `Alt+←` / `Alt+→` |
| Speed · Camera · Scene · Game audio keyframe | `R` · `P` · `H` · `U` |
| Add text · Add marker · Toggle snapping · Frame guide | `T` · `M` · `N` · `G` |
| Slower · Pause · Faster · Step one tick | `J` · `K` · `L` · `,` / `.` |
| Video settings · Iris shaders, when installed | `V` · `Shift+V` |
| Undo · Redo · Save | `Ctrl+Z` · `Ctrl+Y` · `Ctrl+S` |

Click **Music** or the **Audio** track label to add MP3, OGG, WAV, FLAC or M4A tracks from the `music/` folder. Right-click the label to add a game volume keyframe. Play the project to hear imported music with its trim, volume and fades. Live preview requires FFmpeg and a working audio output. Music is mixed separately during video export.

## Export

Press **I** and **O** to select a highlight, then **X** to export it. Select a tab and scroll within it. Use the arrow keys to move through settings across tabs.

Click the live preview or press **Space** to pause and resume it. Watch how framing, shutter settings and frame blending affect a fast turn. The preview uses the frames available during playback, so a demanding high-sample render can look smoother in the final file.

In the editor, **X** renders the complete project with cuts, camera paths, speed changes, text and audio. Timeline renders each frame independently of your window size and the FPS you had while playing.

- **Quick share** · Choose H.264 and a resolution, or use **Fit 10 MB** or **Fit 25 MB** to target an upload limit.
- **Multiple angles** · Press **Q** to queue the current range and settings. Change the camera or range, queue another shot and choose **Export all**.
- **Advanced encoding** · Press **A** in the export dialog for fractional frame rates, supersampling, codec, bitrate, colour range and audio controls. Available encoders depend on your FFmpeg build and hardware. Timeline supports NVENC, AMF, Quick Sync and VideoToolbox.
- **Render controls** · Press **Enter** to finish early and keep the rendered portion, **Esc** to cancel or **F** on the completion notice to open the output folder.

You can also configure exports before opening a clip. In **Settings → Export**, enable **Advanced export settings** and select **Edit**. A valid custom FPS value is saved when you press Enter, move focus or close the Hub.

Find finished files under **Exports** and filter by landscape or vertical format. **Export again** uses the whole source clip with current settings. To render a saved edit, open the project instead.

### Portrait video and presets

In the editor, click **9:16** to set 1080 × 1920 and show the frame guide. Use **G** to toggle the guide. Reposition the camera so your subject stays inside it.

Press **X** and then **P** to open **Presets**. Choose **Shorts 1080** (1080 × 1920), **TikTok 720** (720 × 1280), **Landscape** or a saved preset, then click **Apply selection**. The portrait presets start with the HUD off.

<details>
<summary>Save, share and import export presets</summary>

- To save your settings, click **Save current as**, type a new name up to 18 characters and press **Enter**.
- **Share current** copies the active export settings as JSON. Paths and recording preferences stay private. Clear custom FFmpeg flags before sharing.
- Copy a preset's JSON and choose **Import & apply** to try it. Use **Save current as** to keep a named copy.
- To delete a custom preset, select it and confirm **Remove** within three seconds.

</details>

### Motion blur and frame blending

**In-render motion blur** samples the scene at several moments within each frame. Adjust the shutter angle to change how far moving objects smear. **Post-export blending** renders a high-frame-rate video first, then combines neighbouring frames into a lower-frame-rate result. More samples increase render time.

<details>
<summary>Example settings for blending 360 FPS down to 60 FPS</summary>

For smooth motion through fast turns, enable **Post-export blending** in the video export dialog. Try these settings for your first render.

| Setting | Value |
| --- | --- |
| Render frame rate | 360 FPS |
| Output frame rate | 60 FPS |
| Blend intensity | 1.5× |
| Weighting | Symmetric Gaussian |
| Luma gamma | 1 |
| In-render motion blur | Off |

Each output frame blends nine rendered frames with more weight near the centre. The curve preview shows how intensity and weighting change the result. Choose triangle or box weighting for a different blur profile.

Timeline finishes the high-FPS video, blends it with FFmpeg and copies the audio. Once it verifies the output frame count, the blended video replaces the high-FPS file. Allow space for both files during processing. If the blending pass fails or you cancel it, the high-FPS video remains available.

</details>

## Files and projects

The default storage folder is `Videos/Timeline/`. Change it under **Settings → Storage**.

| Location | Contents |
| --- | --- |
| `<minecraft version>/` | Original `.timeline` clips and recordings |
| `projects/` | Autosaved `.tlproj` edits |
| `music/` | Music available to the editor |
| `exports/` | Rendered videos and PNG sequences |

Open a recording with the **same Minecraft version** you used to capture it. Projects reference their source recordings, so keep the clips when moving or backing up an edit. Mod preferences live in `config/timeline.json` inside your Minecraft instance.

## Common questions

**Can I send a clip to someone who doesn’t have Timeline?**

Export a video. A `.timeline` file needs the mod and a compatible Minecraft installation. A `.tlproj` file also needs its source clips.

**Will Timeline affect performance?**

The rolling buffer uses memory, saving clips uses storage, and replay rendering uses your CPU and GPU. You can play with lighter graphics and enable shaders for export. Try a short range first before rendering a full match with supersampling or blending.

**Why did a highlight go missing?**

Check that recording is enabled and the replay buffer has filled. Automatic events depend on information the server provides. Save important moments manually with **F9**.

**Why can’t I export a video?**

Check that Timeline can find the FFmpeg executable, then try H.264 with a short selection. If a hardware encoder is unavailable, use a software encoder or export PNG frames.

## Credits

Timeline is owned by **2x360 (Kiyne)**. Contributors include **lwkslick** and **rvyyvn**. Its interface uses [Inter](https://rsms.me/inter/) and [Lucide](https://lucide.dev/).

## License

Copyright © 2026 2x360 (Kiyne) and respective rights holders. All rights reserved. See the license included in each JAR.
