<p align="center"><img src="icon.png" width="128" alt="Readout"></p>

<h1 align="center">Readout</h1>
<p align="center">Reads any part of your screen out loud, and translates live streams as you watch.</p>

Readout can read game dialogue to you, enlarge subtitles, follow a scrolling chat, or turn the audio from a stream into English captions. Text recognition, speech and translation run on your Windows PC.

## Get started

Install Readout through FrozenKingdom or download the Windows installer from the [latest release](https://github.com/ShadowHexYT/Readout-releases/releases/latest). The setup guide checks for text recognition, voices and the graphics driver needed for Live. Reopen it from **Settings** at any time.

**Studio** opens by default. Use the layout menu in the title bar to switch to **Companion**, a small window for your second screen. Your active session continues. Readout remembers the layout you chose and keeps the two window positions separate while it runs.

## Read game dialogue

1. Put your game in a window or borderless fullscreen. Open **Screen reader** and choose **Draw a region**.
2. Drag around the dialogue. The picker opens on the display under your pointer. Press **Tab** to change displays or **F** to capture the entire display.
3. Inspect the preview or choose **Test region** to see what Windows recognized, which lines Readout skipped and which voice it picked. **Redraw** adjusts the box.
4. Choose **When to read**, then **Start reading**. Use **Read now** to hear all enabled regions once, even with automatic reading off.

You can draw a region using the keyboard. Press an arrow key to start a box. Use the arrows to move it, Shift with arrows to resize it, and Ctrl for fine steps. Enter saves it. Esc or a right-click cancels.

### Match the game

- For dialogue that appears one letter at a time, use **When the text changes**. If words get cut off, increase **Wait for text to settle** in Reading settings.
- For a chat or combat log, choose **New lines only** for that region. Readout reads the first visible batch, then compares the next batch with the last one. **Read now** always reads the whole region.
- For menus and quest logs, use **Only when I press a key** or give the region its own key. Each region's menu also lets you change the reading order.
- If names appear above the dialogue, turn on **First line is the speaker's name**. Assign voices to individual characters or use the profile voice for everyone. **Skip lines containing** filters prompts such as “Press E to continue.”
- Use the menu next to the profile name to make a profile for each game. Link a game to pause automatic scans when you switch away. With automatic switching enabled, Readout follows a linked game when you return to it while reading. An explicit test or manual read uses whatever is visible in the saved area.

Exclusive fullscreen games and protected video may give a black image or hide the overlays. If the game moves to another display or changes resolution, redraw the regions.

## Choose a voice

Open **Voices** and press play next to a name to compare voices. You can preview all eight English voices before downloading anything.

| Pack | Voices | Download |
| --- | --- | --- |
| [Kokoro](https://huggingface.co/hexgrad/Kokoro-82M) | June, Ellis, Clara, Theo and Heart | 350 MB |
| [Qwen 3](https://huggingface.co/Qwen/Qwen3-TTS-12Hz-1.7B-CustomVoice) | Aiden, Serena and Ryan | 2.3 GB |

Kokoro starts faster for short lines. Qwen 3 needs more memory and CPU and may take a few seconds to start.
Download a pack, then choose **Use** to make a voice your default. To hear your own text, type it under **Try it** and choose **Read it**.
Use **Reading settings** to give a profile or a character a different voice. Word highlighting for the two packs is approximate.

Mimir and Readout share these downloads on the same Windows account. Each app keeps its own selections.
These eight voices replace Windows speech. Previous Windows assignments follow the new default, June, or Aiden if only Qwen 3 is installed.
You can download the selected voice pack in setup or under **Voices**. Choose **Refresh** to check for a pack installed by Mimir.

## Follow a stream

1. Start playback in your browser, player or game. Open **Live translate** and pick the app. Refresh the app list if you started playback after opening Readout. **Every app except Readout** includes other audio such as voice calls and notifications.
2. Choose the spoken language. Use **English** for translation or **Original language** for a transcript in the language being spoken. You can show the original line above the English translation.
3. Open **Live settings** and download a speech model once. **Better** is a good starting point. Choose **Fast** if the transcript falls behind. Download progress continues when you switch pages. You can cancel a download and try again.
4. Choose voice, captions or both, then **Start listening**. Readout waits for pauses in speech. The first start can take longer while the model loads.

**Stream** adjusts the original app's volume while Live runs. **Voice** adjusts Readout. Stopping Live restores the original mix. The voices are designed for English. To follow a stream in another language, use captions in the original language or translate it into English. If you scroll up in the transcript, **Jump to latest** resumes following the conversation.

Screen reading and Live run one at a time. Starting one stops the other. Changing the Live source, model or language starts a new transcript. **Copy session** copies up to the last 500 lines, oldest first.

## In-game controls

Open the quick panel on the screen under your pointer with **Ctrl+Shift+Q**, from Studio or from the tray. Adjust the voice and mix, toggle captions, replay the last line, or start and stop the active mode. Close the panel with Esc, the same shortcut, or a click outside it. A linked game's automatic reading resumes when the game regains focus.

| Default shortcut | Action |
| --- | --- |
| Ctrl+Shift+Q | Open or close the quick panel |
| Ctrl+Shift+R | Start or stop screen reading |
| Ctrl+Shift+E | Read enabled regions now |
| Ctrl+Shift+X | Stop the current playback and clear queued speech |
| Ctrl+Shift+Z | Replay the last line in the active mode |
| Ctrl+Shift+N | Draw another region |
| Ctrl+Shift+T | Start or stop Live translate |

Change or turn off any shortcut in **Settings**. If another app owns a shortcut, choose a different combination.

## Captions, sound and history

In **Reading help**, choose the caption display, size, font, background, position and word highlighting. Automatic placement follows the region being read. Live uses the main display by default. **Captions only** works without a voice pack.

**Lower other apps while reading** temporarily lowers other audio sessions while Readout speaks. This can include voice chat. During Live, this setting also lowers the original stream relative to the Stream slider.

Readout keeps up to 500 recognized lines in local History by default. Turn off **Keep a history of read lines** to stop new saves. Use **History** to search, replay, copy or remove saved lines. Clear existing entries separately. With History off, copy any Live transcript you want before stopping. A full-screen region can include private text, so use a smaller box when possible.

Readout keeps screen previews in memory and processes audio locally. It uses the network for updates and model downloads. Windows may omit Readout's overlays and any Readout window overlapping an active region from screen recordings.

## Requirements

- 64-bit Windows with Windows text recognition installed for the language you want to read. Download an English voice pack for spoken playback. Qwen 3 needs an x64 processor with AVX2, FMA and F16C.
- Live translate needs Windows process loopback audio and a graphics driver with **Vulkan**. Windows 11 is recommended. If setup reports missing Vulkan support, update your driver through [NVIDIA](https://www.nvidia.com/en-us/drivers/), [AMD](https://www.amd.com/en/support/download/drivers.html) or [Intel](https://www.intel.com/content/www/us/en/support/detect.html), then restart Readout. Screen reading works without Vulkan.
- Live translate uses whisper.cpp. English is the translation target. Recognition can miss short phrases or make mistakes with background noise, music and overlapping speakers.
