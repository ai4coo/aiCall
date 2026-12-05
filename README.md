# aiCall

All of aiCall's functions are also part of
[aiVoiceTools](https://github.com/ai4coo/aiVoiceTools), which also has text to speech, voices and
transcripts.

Hosts and joins voice calls between computers, records them, and cleans up the recordings, all
on this computer: no account, no server in between, no upload. Everyone in a call hears everyone
else; the host can record every voice as its own track, remove background noise with Clean
Audio, even out the loudness, and save a multitrack WAV, a mono mix and an MP3.

aiCall is the call part of [aiVoiceTools](https://github.com/ai4coo/aiVoiceTools) on its own: the same Call tab and sound settings, without
speech, voices or transcripts. The two apps can call each other.

Runs on a Mac with Apple Silicon (M1 or later) and macOS 14 or later, on 64-bit Windows, and on
64-bit Linux (a .deb package for Debian and Ubuntu). Clean Audio uses the graphics card through
Metal on a Mac and Vulkan on Windows and Linux (any recent graphics card), and the CPU without
one. There is no CUDA build of aiCall.

<!-- toc -->
**Contents**

- [Install](#install)
- [The window](#the-window)
- [Calls](#calls)
- [Settings](#settings)
- [Where things are kept](#where-things-are-kept)
- [Advanced topics](#advanced-topics)
  - [Running a second copy](#running-a-second-copy)
- [License](#license)
- [Credits](#credits)
<!-- /toc -->

## Install

Download the file for your computer from the [Releases](https://github.com/ai4coo/aiCall/releases/latest)
page. Each release lists the SHA-256 checksum of every file in `SHA256SUMS`; see
[CODE-SIGNING-POLICY.md](CODE-SIGNING-POLICY.md) for how to check a download.

**Mac:** open `aiCall-<version>-mac-arm64.dmg` and drag **aiCall** into **Applications**. The app
is signed with an Apple Developer ID and notarized by Apple, so it opens like any other app.

**Windows:** run `aiCall-Setup-<version>-vulkan-win-x64.msi` and approve the administrator
prompt. It installs for all users and adds Start menu
and desktop shortcuts and the firewall rule calls need. A zip of the same build runs without
installing.

**Linux:** install the package with apt, which also installs the libraries it needs:

```
cd ~/Downloads; sudo apt install ./aicall_<version>_amd64.deb
```

**Audio devices for App Input and Browser Input (Mac and Windows):** the first time aiCall starts
it installs its own audio devices, **aiCall App Feed**, **aiCall App Mix**, **aiCall Browser
Feed**, **aiCall Browser Mix** and **aiCall Full Mix**, so other apps can join a call (see
[Calls](#calls)). The Mac asks for your password once; Windows asks for administrator approval.
On every later start the app compares the installed devices with the copy it carries and updates
them only when they differ. **App audio driver** in Settings, Call installs or removes them by
hand. The devices are aiCall's own, so they sit beside aiVoiceTools' devices on a computer that
has both. The MSI has them as the option **App audio driver**, on by default; leave it out on a
computer with Secure Boot on. On Linux nothing is installed: the app makes the devices itself
through PipeWire while App Input or Browser Input is on.

Only one aiCall runs at a time. Opening it again brings the open window to the front.

## The window

aiCall has one tab, **Call**. The sliders button at the top right opens **Settings**, and
**Help** in the bar at the bottom opens the help.

Options sit in cards with a small gray heading, and each option is one row: its switch on the
left, its name, a short gray line on what it does, and its control on the right. An option that
only matters while another is on sits indented under it and is hidden while that one is off.
Options most people never change are under **Advanced**, closed until you open it.

The bar at the bottom has **Record**, **Help** and **Open folder** (the save folder), the status
line, and the microphone light.

## Calls

The **Call** tab carries live voice between copies of aiCall (and of aiVoiceTools, which
speaks the same call protocol) on different computers, over the Internet or a local network.
Everyone in a call hears everyone else and never themselves. **Headphones are required**: there
is no echo removal, so speakers would send the others their own voices back.

**Hosting a call**

1. Turn on **Host**. The app picks a new random port (10,000 to 65,535), asks the router to open
   it (UPnP, then PCP, then NAT-PMP) and finds this computer's Internet address. The port stays
   open while Host is on and closes when Host turns off or the app quits.
2. Send the address shown (like `203.0.113.5:47100/k7m2q9ab`) to the others yourself, by text
   message for example. **Copy** puts it on the clipboard. The part after the slash is a one-time
   code: a caller without it is turned away, and a new one is made each time Host turns on.
3. Turning Host on also joins you to your own call. While **Your name** is still empty, you join
   as "Host"; a name you typed is kept. To end the call, turn Host off (guests turn **Join**
   off).

Behind a router the address shown is the outside (Internet) address. On the same local network,
most routers can't reach their own outside address from inside, so send the local address shown
under it instead (it has its own **Copy**).

If the router's own Internet address is in the range providers share among customers
(carrier-grade NAT, 100.64.0.0/10), no port can be opened and the tab says this computer can't
host; you can still join other people's calls. If the router reports a private address, or one
that differs from what the Internet sees, another router (often the provider's modem) may sit
in front of it: the tab notes this, and if callers from outside get no answer, forward the UDP
port on that one too, or turn on its bridge or passthrough mode. If the router has UPnP, PCP and
NAT-PMP turned off, forward a port on the router yourself and turn on **Use my own port** in
Settings with that port.

On Windows, the setup program adds a Windows Firewall rule ("aiCall calls") that lets
aiCall receive calls on any port. A copy run from the zip has no such rule: the Host a call card
says so, and calls need aicall.exe allowed in Windows Security under "Allow an app through
firewall".

**A local guest on their own headset**

A second person at the host's computer can join the call on a USB headset of their own. In the
**Host a call** card, with Host on, turn on **Local guest**, type the **Guest name** and pick the **Guest
microphone** and **Guest headphones**: the headset's own, not yours. The guest joins once Host is
on and both are chosen, and is in the sessions list like anyone calling in: their own track,
recording and level meter, and their headphones play everyone but themselves. The headset is
remembered for next time. The guest's sound cards are fixed while they are in the call; turn Local
guest off to change them (not while a take is on or its recordings are being saved). A Bluetooth
headset drops to a lower-quality mode while its microphone is open, so a USB or wired headset
sounds better.

**Other apps in the call: App Input and Browser Input**

Two other apps on the host's computer can join the call, each with its own track and recording:
**App Input** (a jingle player, a music player, an AI voice app) and **Browser Input** (a web
browser, for example someone on a web call or a page that plays sound). The two work the same way,
each with its own pair of audio devices. aiCall carries these devices (**aiCall
Devices**). It installs them the first time it starts, and on every start it checks their version
and updates them when a newer copy came with the app. The Mac asks for your password and Windows
asks for administrator approval, and the sound stops for a moment while they install. On Linux
nothing is installed and nothing asks for approval: while an input is on, the app makes its devices
itself in PipeWire (the sound system of current Linux desktops), and they go away when it turns off
or the app quits.

In the **Host a call** card, with Host on, the **App Input** and **Browser Input** rows come first.
Turn one on and its name row appears under it (**App Input name**, **Browser Input name**): type
what everyone sees for that sound. The level meter on the row shows what the app plays. These
devices appear in other apps (on a Mac and on Linux each pair while its switch is on, and Full Mix
while either is on; on Windows whenever the driver is installed):

- **aiCall App Feed** and **aiCall Browser Feed**: audio coming into aiCall. Choose one as the
  other app's speaker or output; what the app plays joins the call.
- **aiCall App Mix** and **aiCall Browser Mix**: audio going out of aiCall. Choose the matching
  one as that app's microphone or input. It carries everyone in the call except that app's own
  sound, so the app and the browser hear each other.
- **aiCall Full Mix**: audio going out of aiCall, for a recorder. It carries the whole call,
  both inputs included.

Three examples:

- **An AI voice app as a guest.** In the AI app, set the speaker to **aiCall App Feed** and the
  microphone to **aiCall App Mix**. It hears everyone in the call and answers into the call, and
  never hears its own voice back.
- **Someone on a web call.** In the browser's call page, set the speaker to **aiCall Browser Feed**
  and the microphone to **aiCall Browser Mix**. The person on the web call hears everyone else and
  joins the call as one more guest.
- **An external recorder for a backup recording.** In the recorder, set the input to **aiCall Full
  Mix**. It records the whole call, every guest and both inputs included.

Each input joins once Host is on. An app with no device setting of its own uses the computer's
default output: choose its Feed in the sound settings while it plays. The devices are mono, 48 kHz.
They never become your default speakers or microphone.

To remove aiCall Devices, press **Remove app audio driver** in Settings, Call (turn App
Input and Browser Input off first). aiCall then leaves them off until you press **Install app audio driver**
there. On a Mac you can also run this in Terminal:

```
sudo rm -rf /Library/Audio/Plug-Ins/HAL/aiCallDevices.driver; sudo pkgutil --forget com.taketwopartners.aicall.devices; sudo killall coreaudiod
```

On Windows the devices are a small audio driver. Until it has a Microsoft signature, Windows loads
it only on a computer in test mode; aiCall says so in Settings instead of installing it.
To install or remove it by hand, open a command prompt as administrator in the **devices** folder
next to aiCall.exe and run:

```
aicall-devices-setup.exe install aicall_devices.inf
aicall-devices-setup.exe remove aicall_devices.inf
```

**Joining a call**

Type **Your name**, turn on **Join** in **Join a call**, paste the address the host sent into
**Host address** and press **Call Remote**. If nothing answers within 15 seconds, the status line
says so, with what to check. Turning **Join** off leaves the call. Host is off while you are in someone else's call.

**Sessions**

The sessions list shows who is in the call (grayed out when not connected). The host's computer
sees everyone and can rename and mute anyone; a remote sees only its own session and can rename
and mute only itself. The names show in full, up to 40 characters. A muted session is heard by no one. Each session has
one **Mute**, linked between the host and that session: either side can turn it on or off, the
last change wins, and both see the same. Everyone who joins the host's call (remote callers, App
Input, Browser Input and the Local guest) starts muted: the host, or the guest itself, turns
**Mute** off once they are ready. The host's own row starts open. The **Status** light beside each name shows
the share of its sound packets lost in the last minute: green under 4%, yellow from 4% to 15%, red
over 15%, and red at once after a second with no sound at all. Hovering over it shows
the numbers: packets lost, the round trip to the host, jitter (how unevenly packets arrive)
and how long this computer holds that voice before playing it, and the Volume, Noise Gate and
Compression that person's own computer says it applies to its microphone (it is applied there,
before sending). Beside each **Mute** switch a meter shows that
session's live level: your own microphone on your row, each voice as heard here on the others.

Each session also has a **Volume** slider (-24 to +12 dB, 0 dB to start) to turn that person up
or down so everyone is about as loud, a **Noise Gate** slider (-50 to -20 dB, -30 dB to start),
which fades out sound quieter than its level, never above the voice itself: the gate measures
each input's noise floor and speech level as it goes, and for a quiet microphone (such as a
low line input) it opens 12 dB under that speech instead, though never closer than 6 dB to the
noise floor, so the level chosen can never take out the speech, and a **Compression** switch (2:1, never over
-3 dB), the last two the same as for speech made in the app. Only the host's computer sets them, for every session
including its own; a remote sees its own. The host's computer remembers them by name: when a
name it has set them for is in the call again (App Input and Browser Input included), it gets the same
settings back, even after the app restarts; a new name starts at the defaults. They apply to the live sound everyone hears, and to
each voice in the multitrack WAV (below); the single recordings keep the microphone as it was.

**Recording a call**

Host and Call Remote start a call that is not recorded, so everyone can talk first. When
everyone is ready, the host presses **Record** at the bottom of the Call tab; it turns into
**Stop**, and the others see "Recording". Each computer records its own microphone as it comes
in (48 kHz, 24-bit mono WAV), silent while muted, straight to `<time>-<name>-backup.wav`, which
is never changed afterwards for any reason; someone who joins during
the recording is recorded from then on. The host's computer also keeps a copy of each guest as
heard in the call ("call copy"), in case a guest's own recording never arrives; it stays after
the guest's own recording is in, to compare or delete by hand. Each recording's files go in a
folder of their own inside the save folder, named after when the recording started
(`2026-11-25 06-10-00`); on the Call tab, **Open folder** opens the last recording's folder.

**Stop** ends the recording; the call stays connected. Each guest's computer then sends its
recording to the host on its own, in 1 MB parts, each checked on arrival; a broken-off sending
picks up where it stopped, and the whole file is checked before it is kept. The **Recording**
column shows Waiting, then Saved.

Hanging up (turning **Join** off) is grayed out while recording, and after Stop until the recordings are safe: for a
guest until the host has its recording, and for the host (with Host off) until every guest's
recording is saved. A guest whose recording could not be sent after five tries may hang up; its
own copy stays in its recording folder.

On the host, a **Finishing** row under the Host switch shows what happens after Stop: whose
recording it is waiting for, then each step on the recordings (Clean Audio, Normalize Loudness,
and the multitrack and mono files), with a bar and about how long is left. The status
bar shows the same. The time left is learned from each recording this computer finishes.

Once every recording is in, the recording's folder on the host has (`<time>` is when the
recording started):

- `<time>-<name>-backup.wav` for each session (the host, every guest, App Input and Browser
  Input): its microphone as recorded, with no Volume, Noise Gate or Compression (only the
  High-pass filter, when it is on in Settings). It is written once and never changed: every
  other file below is made from it;
- `<time>-<name>.wav` for each session: the finished voice. It starts as a copy of its backup (a
  file of its own, never read-only even when the backup is), then Clean Audio (when on), that
  session's Noise Gate and Compression as they were during the recording, and Normalize Loudness
  (when on) are applied to it, in that order;
- `<time>-multi.wav`: every voice in one file, one mono channel each (the host first, then the
  guests in the order they joined, then App Input and Browser Input), lined up in time, 48 kHz 24-bit, each channel named after
  its session (in an iXML chunk, which most audio editors read). Each channel is that
  session's `<time>-<name>.wav` (already gated and compressed) with its Volume as it was during
  the recording, following each change the host made; the Noise Gate never takes out speech (see
  below);
- `<time>-mono.wav`, with **Merged Mono** on: the multitrack WAV mixed down to one mono WAV,
  turned down as a whole if needed so it never clips; with Normalize Loudness on, the mix is
  then brought to -16 LUFS too;
- `<time>-mono.mp3`, with **Merged Mono** on: made every time beside the mono WAV, the same mix
  as an MP3 (mono, 128 kbit/s, the app's own encoder). With Merged Mono off there is no mono mix,
  so no MP3 either.

The switches in the **Host a call** card on the Call tab, under the addresses (shown while Host is
on), choose what is made. **Multi Master** (on to start) makes the
multitrack WAV; with it off, only each person's own WAV is kept. **Merged Mono** makes the mono mix and shows only while Multi Master is on.
**Clean Audio** (off to start) runs each person's recording, the host's own included, through
the Voice Isolator once every recording is in, before anything else is made from it: background
noise, music and echo are removed and the voice is kept. It works on each `<time>-<name>.wav`, never on the backup, so the multitrack WAV and the mono mix are both made from clean
voices. It uses the GPU (the CPU without one), and the model (256 MB) is downloaded into the
models folder the first time. A recording that cannot be cleaned is kept as recorded, and the
Call tab says why. Cleaning only ever takes out noise: a quiet recording (a low line input) is
brought up for the cleaner and back down after, and when the cleaned recording would have lost
more than a fifth of its speech (or the GPU gave back numbers that are not sound), it is cleaned
again on the CPU, and the rest of the take with it; only if the CPU cannot clean it either is it
kept as recorded. The recordings of App Input and Browser Input are never cleaned, since they are
often music or other sound the cleaner would remove.
**Normalize Loudness** (off to start, under Clean Audio) then brings each person's recording to
the same loudness: it is measured the EBU R128 way (ITU-R BS.1770) and its level changed so it
lands at -16 LUFS, with its true peak kept at or under -1 dBTP by a look-ahead limiter, so a
recording with sharp peaks still reaches the target. It runs after Clean Audio and
before the multitrack WAV and the mono mix are made, so they both use the evened
recordings, and each person's Noise Gate level moves with their recording, so it still sits as
far under the voice. A very quiet recording (someone who stayed muted) is turned up by at most
24 dB, so room noise does not become as loud as speech. Only each `<time>-<name>.wav` (and the mono mix) is changed, never a backup and never the live call. A recording with no sound in it is left as it is.
The steps after the call (the copies, Clean Audio, the Noise Gate and Compression, Normalize
Loudness, the multitrack and the mono mix) write to `aicall.log` in the app's data folder
(on Windows `%APPDATA%\aiCall\data\aicall.log`), in lines starting with `call:`:
any step that fails always, and with Settings > **Debug log** on, each step's result, time and
levels too.

**Sound cards**

**Microphone** and **Headphones** pick the sound cards for calls (the system's default unless
chosen); a change applies to the next call. Calls send 48 kHz mono voice, encoded with Opus.

## Settings

**Settings** opens from the sliders button at the top right. Its cards are **General**,
**Sound**, **Call**, **License** and **About**.

- **General**: **Theme** (Auto, Dark, Light; Auto follows the system), **Save folder** (where
  recordings go), and **Debug log**, which writes each call step's result, time and levels to
  `aicall.log`; **Open File** opens the log.
- **Sound**: **High-pass filter**, which takes out rumble below the voice from your microphone
  before anything else.
- **Call**: the call port (**Use my own port** for a router you set up by hand) and **App audio
  driver**, which installs, updates or removes aiCall's audio devices.
- **License** and **About**: the license, the version, build and commit, and Donate.

## Where things are kept

- Settings: `~/Library/Application Support/aiCall/settings.toml` (Windows
  `%APPDATA%\aiCall\data`, Linux `~/.local/share/aicall`)
- The Clean Audio model: the `models` folder beside it
- Recordings: the save folder (Settings, General), one folder for each take

To remove the app completely, delete it from Applications and delete the
`~/Library/Application Support/aiCall` folder.

## Advanced topics

### Running a second copy

A second, separate copy (for trying a new version beside the everyday one) starts with the
`AICALL_HOME` variable naming a folder: its settings, log and recordings go there, its title says
"(separate copy)", and it runs alongside the everyday copy. It uses the standard models folder
(or the one `AICALL_MODELS` names). For example, in PowerShell:
`$env:AICALL_HOME = "C:\test-home"; .\aicall.exe`; on a Mac:
`AICALL_HOME=~/test-home /Applications/aiCall.app/Contents/MacOS/aicall`.

## License

aiCall is licensed under MIT + Commons Clause (see [LICENSE](LICENSE)), with Take Two Partners, LLC as
licensor and copyright holder. The Clean Audio model weights come under their own license,
listed in Credits below.

## Credits

- **Voice isolation (Clean Audio):** the
  [Voice Isolator](https://github.com/inworld-ai/voice-isolator) models by Inworld AI
  ([Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0), weights and code; notice
  in [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md#inworld-voice-isolator-notice)). The weights are downloaded from
  Hugging Face when first needed. The engine is our own, written in Rust on ggml, and its output
  matches the reference implementation's.
- **Tensor library:** [ggml](https://github.com/ggml-org/ggml) (MIT), from the tree in
  [Breeze-TTS-2.cpp](https://github.com/HoppouAI/Breeze-TTS-2.cpp) by HoppouAI (Apache License
  2.0), with the changes listed in
  [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md#changes-to-breeze-tts-2cpp).
- **Other open source parts:** listed with their licenses in
  [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).
- **Voice codec:** [Opus](https://opus-codec.org) (BSD).
- **MP3 encoder:** our own, written in Rust from the published MPEG-1 Audio standard
  (ISO/IEC 11172-3, Layer III), using the standard's own Huffman code and filter bank tables.
