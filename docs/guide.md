# FragRewind guide: from a demo to a finished clip

This guide is for CS2 players who are opening FragRewind for the first time. You'll learn how to record highlights from a demo, record the game from your screen and edit a clip. To get Premium, see the [README](../README.md#free-and-premium).

- [Record highlights from a demo](#record-highlights-from-a-demo)
- [Record several demos in a row](#record-several-demos-in-a-row)
- [Set up the clip your way](#set-up-the-clip-your-way)
- [Record the game from your screen](#record-the-game-from-your-screen)
- [Edit a clip](#edit-a-clip)
- [Troubleshooting](#troubleshooting)

## Record highlights from a demo

### Before you begin

- Counter-Strike 2 and Steam are installed, and you're signed in to Steam.
- You have a `.dem` demo file. You can download CS2 match demos in the game's **Watch** tab, and FACEIT demos on the match page. You don't need to unpack a FACEIT `.dem.zst` file: FragRewind does it.
- CS2 and FACEIT are closed. Exit FACEIT completely, including its anti-cheat. FragRewind starts CS2 with the `-insecure` option: in this mode VAC is off, and the game doesn't connect to VAC servers. After recording, start CS2 for play as usual, from Steam.

### Steps

1. Open **Demo processing** and click **Open DEM**. You can also drop a `.dem` file onto the page or open it from Explorer with **Open with**. FragRewind finds demos in the CS2 match folder and in Downloads by itself and lists them on the empty page.
2. Wait until "Demo analyzed" appears at the bottom.
3. Pick a player in the field at the top. The field blinks until you open it.
4. Choose a mode:
   - **Moments**: kill streaks from 2K to ACE.
   - **Clutches**: rounds where the player was left alone against the enemy team.
   - **Deaths**: how the player died. Use the sliders on the right to set how many seconds to show before and after the death.
5. Select the rows you want. Each mode keeps its own selection, and recording captures everything selected in all three modes.
6. On the right, set up the clip in the **Main**, **Camera**, **HUD** and **Crosshair** tabs (see [Set up the clip your way](#set-up-the-clip-your-way)).
7. Click **Record selected** and choose a folder for the MP4 files.
8. Don't touch the CS2 window while it records. FragRewind opens the game, records the moments at maximum graphics, restores your graphics settings and closes CS2.

The clips appear in a "Map - Player" folder with "Moments", "Clutches" and "Deaths" folders inside. To edit them right away, click **Open in editor**.

## Record several demos in a row

1. Open the first demo, then click **More demos** or drop more `.dem` files onto the page. With Premium, you can add a whole folder with **Folder**.
2. Wait until each demo is analyzed.
3. In **Player for all**, pick a player. FragRewind selects that player in every demo where they appear.
4. In the **Select in the whole queue** menu, choose what to select: all moments, aces, 4K and up, or 3K and up.
5. To change the selection in one demo, click its row. To change the order, drag a row by the handle on the left.
6. Click **Record all**.

While the queue records, the menu on the left shows its progress, for example `2/5`. You can skip a demo, or cancel the queue and continue it later. The free version holds up to 3 demos in the queue.

## Set up the clip your way

### Main tab

- **Resolution**: 16:9, stretched 4:3 or vertical 9:16 for Shorts and TikTok. 4K and 2160 × 3840 are Premium.
- **FPS**: 30, 60, 120 or 240.
- **Maximum graphics**: CS2 records at maximum settings, and your settings come back after recording.
- **X-ray**: players are visible through walls.
- **FOV**: the field of view.
- **Killfeed**: how many seconds a killfeed line stays on screen. Clear the checkbox to record without a killfeed.
- **Player voices**: you hear both teams talking, and the moment is played whole, without cutting pauses. If the demo has no voice chat, as in matchmaking, the checkbox is unavailable.
- **Long pauses**: what to do with pauses between kills: cut them with a transition (the default), speed them up, show a camera flight (**Cinematic**) or the last kill through the victim's eyes (**Enemy's eyes**). Cinematic works in horizontal first-person video. The selected mode is described under the list.

In vertical video, CS2 cuts off nicknames in the killfeed. That's why FragRewind hides the game's killfeed and draws a full one after recording, with weapon icons from your CS2.

### Camera tab

- **Angle**: first person and Reverse POV are free. Reverse POV shows the kill through the victim's eyes. Select both, and the same kills follow the moment through the enemies' eyes. Reverse POV alone works for moments, both angles together work for moments and clutches. Deaths are recorded in first person. GoPro on the shoulder, GoPro on the barrel and your own HLAE XML camera path are Premium. With Premium you can also record deaths from a GoPro camera.
- **Flash reduction**: how much weaker flashbangs look (Premium).
- **Merge selected clips into one MP4**: all moments in one file. The separate clips are saved next to it.

### HUD tab

To use a new nickname, enter it in **Custom nickname**: it replaces the player's nickname in the killfeed, in the effect and on the HUD plate. Leave it empty to keep the nickname from the demo.

Choose what the video shows:
- **Nickname effect**: the nickname appears at the start of the clip and disappears. Set its color, position, time on screen and one of six animations.
- **HUD plate → Round result**: the player's nickname and the result (1K–4K or ACE) at the start of the clip.
- **HUD plate → Kill counter**: a cell lights up on every kill.
- **No HUD**: a clean video without the nickname, plates or bomb timer.

The **Player avatar instead of the logo** checkbox puts the Steam avatar into the plate (Premium).

The **Pressed keys (BETA)** checkbox shows the player's WASD, Shift, Ctrl, Space and E from the demo. A pressed key lights up orange. The keys are shown only with the player's own view and not together with the nickname effect.

With a HUD plate, in clutches "CT n : T m" plates and the bomb timer appear at the top.

### Crosshair tab

- **Player's own**: the player's crosshair from the demo. In a queue, each demo uses its own player's crosshair.
- **Custom code**: paste a CS2 crosshair share code, for example from the game settings.
- **Standard**: the default CS2 crosshair.

### Movie Maker Studio · Premium

For movie-making, open **Movie Maker**. There you can replace the player's nickname in the killfeed, choose up to 300 FPS, and record HLAE passes (Alpha, Green Screen, depth, world, weapons, particles) in EXR or MOV with separate WAV audio.

## Record the game from your screen

1. If you're recording CS2, set the game's display mode to **Fullscreen Windowed**. In regular fullscreen, the recording stops.
2. Open **Screen recording** and choose **Window** (the game window) or **Monitor**.
3. In **Quality**, choose Compact, Balanced or Maximum. You can also change the resolution, FPS, codec and file format separately.
4. In **Audio**, turn on game sound and your microphone.
5. Click **Start recording** or press **Ctrl+Shift+F9**. To stop, press them again.

If you minimize the game or cover it with another window, that time is cut out of the recording. Recordings go into a subfolder named after the game. To open the folder, click **Open folder** at the bottom of the page. FragRewind remembers your folders, FPS, bitrate and microphone.

### Instant Replay

1. Turn on **Instant replay**. The block gets an orange frame. You can choose the clip length and the key there.
2. Play as usual.
3. After a good moment, press **F8**. The last seconds are saved as a clip in the "Replays" folder, and Instant Replay keeps running.

## Edit a clip

1. Open **Video editor** and add clips to **Media**. Recorded highlights get here with **Open in editor**.
2. Select a clip and click **Add to timeline**.
3. On the timeline, trim a clip by dragging its edges, split it with the scissors, or reorder clips.
4. To make a transition, drag a clip onto the one next to it. The longer they overlap, the longer the transition.
5. To fade the video in or out, pull the white dot at the start or at the end of the timeline.
6. On the right, use the **Clip**, **Color** and **Audio** tabs to adjust framing, color and volume. **Trim edges** crops the frame with the mouse.
7. Click **Export MP4** and choose a compression mode.

To come back to the edit later, click **Save**: the project is saved to a `.qhs` file.

## Troubleshooting

| Problem | What to do |
| --- | --- |
| Windows shows a blue window during installation | Click More info → Run anyway. FragRewind isn't signed with a certificate yet. |
| The player isn't in the list | Check that this is the demo of the right match. In a queue, such a demo is marked "Player not in demo". |
| CS2 screen recording stops right away | Set CS2 to "Fullscreen Windowed". |
| You can't join a match after recording a demo | Close the CS2 window that FragRewind opened, and start the game from Steam. |
| A window says "The recording stopped" | Click **Continue recording**. The finished videos are saved, only the missing ones are recorded. |
| Something else | Write on [Telegram](https://t.me/quakelele) or open an [issue](https://github.com/quakelele/fragrewind-releases/issues). |
