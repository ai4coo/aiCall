# aiCall

All of aiCall's functions are also part of
[aiVoiceTools](https://github.com/ai4coo/aiVoiceTools), which also has text to speech, voices and
transcripts.

Hosts and joins voice calls between computers, records them, and cleans up the recordings, all
on this computer: no account, no server in between, no upload. Everyone in a call hears everyone
else; the host can record every voice as its own track, remove background noise with Clean
Audio, even out the loudness, and save a multitrack WAV, a mono mix, an MP3 and subtitles
(.srt) of what each person said.

aiCall is the call part of [aiVoiceTools](https://github.com/ai4coo/aiVoiceTools) on its own: the same Call tab and sound settings, without
speech, voices or a Transcribe tab. Its speech to text is used only for the subtitles of call
recordings. The two apps can call each other.

Runs on a Mac with Apple Silicon (M1 or later) and macOS 14 or later, on 64-bit Windows, and on
64-bit Linux (a .deb package for Debian and Ubuntu). Clean Audio uses the graphics card through
Metal on a Mac and Vulkan on Windows and Linux (any recent graphics card), and the CPU without
one. The subtitles use the same GPU and are made only on a GPU. There is no CUDA build of aiCall.

<!-- toc -->
**Contents**

- [What's new in 0.6](#whats-new-in-06)
- [What's new in 0.5.9.1](#whats-new-in-0591)
- [What's new in 0.5.9](#whats-new-in-059)
- [What's new in 0.5.8](#whats-new-in-058)
- [Install](#install)
  - [Pre-release limitation: Windows with Secure Boot on](#pre-release-limitation-windows-with-secure-boot-on)
- [The window](#the-window)
- [Calls](#calls)
- [Settings](#settings)
- [Where things are kept](#where-things-are-kept)
- [Advanced topics](#advanced-topics)
  - [LiveStream to an Icecast server](#livestream-to-an-icecast-server)
  - [Running a second copy](#running-a-second-copy)
- [Future features](#future-features)
- [License](#license)
- [Credits](#credits)
<!-- /toc -->

## What's new in 0.6

The full list is in the [release notes](https://github.com/ai4coo/aiCall/releases).

- **A light beside each person's Noise Gate** shows red while the gate fades their sound out and
  gray while the sound passes. The Noise Gate goes from -50 to -30 dB and starts at -40 dB.
- **Call audio no longer turns garbled after a short dropout:** the playback buffer waits a
  little longer when the sound runs dry.
- **Record shows a running timer** at the right of its row; after Stop it shows the take's length.
- **Settings > Text size** (Small, Default, Large, Larger) grows or shrinks everything in the
  window, and the window fits itself to the size.
- **Headphone volume** row, combined subtitles named `<time>-mono.srt` with Merged Mono, a
  **File Cleanup** setting, and the silent microphone warnings are gone.

## What's new in 0.5.9.1

- **Subtitles need a GPU:** on a computer without a graphics card or a strong built-in GPU,
  Settings, **Subtitles** is grayed out and off, with the note "No GPU found".

## What's new in 0.5.9

- **Subtitles for call recordings:** after each recording, an `.srt` for each person and one
  with everyone, made on this computer by speech to text. Turn it on or off, and download the
  model ahead of time, in Settings, **Subtitles**. It needs a GPU (a Mac, a graphics card or a
  strong built-in GPU). See [Calls](#calls).
- **Call several waiting guests** from the same **Call a guest** row.

## What's new in 0.5.8

The full list is in the [release notes](https://github.com/ai4coo/aiCall/releases).

- **Call chat:** text chat under the sessions list for the host and every guest, up to 1,000
  characters a message, with clickable web links. It fills the room left in the window and is
  saved with each recording as `<time>-chat.txt`. See [Calls](#calls).
- **Call a guest / Wait for host:** when the host can't be reached from the Internet, the guest
  waits and the host calls it, so only one of the two computers needs an open port.
- **Port 7171 by default:** Host uses UDP port 7171, or a random port when 7171 is taken; **Use
  my own port** in Settings starts at 7171 too.
- **Kick** sits right of each guest's name. A kicked Local guest, App Input or Browser Input has
  its switch turned off, so it can be turned on again.
- **Fold the call cards:** an arrow on the **Host a call** and **Join a call** headings folds the
  card while the call goes on. **Record** folds the Host card and **Stop** opens it again.
- **Switch microphone and headphones mid-call,** even while recording, without dropping. If one is
  unplugged, the call falls back to the system default and goes back when it returns.
- **Channel list for audio interfaces:** an interface with more than two inputs shows a channel
  list right of the microphone, with the interface's own channel names on a Mac (for example
  "5: Analog 1"). Only that channel is heard (channel 1 to start), so the interface's other inputs
  and loopback channels never reach the call. **Headphones** on such an interface get a pair list
  the same way (1-2 to start, or All channels): the call plays on that pair only, for example 3-4
  when your headphones are fed from outputs 3 and 4. Both are kept for each device and can be
  changed during a call.
- **No more stuck takes:** a guest's recording that makes no progress for 60 seconds after Stop
  is taken from the host's call copy instead.
- **One Compression switch** in Settings, Sound, for every seat (still applied to each person's
  own track). **Noise Gate** starts at -40 dB.
- **Meters** for App Input and Browser Input show the app's sound before Mute, so they move while
  muted. The **Record** light in the bottom row blinks while a call is recorded, and **Open
  folder** opens the last recording again.
- **New release files:** Windows comes as a zipped MSI and Linux as a Vulkan deb. See
  [Install](#install).

## Install

Download the file for your computer from the [Releases](https://github.com/ai4coo/aiCall/releases/latest)
page. Each release has three files (and `SHA256SUMS`, their SHA-256 checksums):

| Computer | File |
| --- | --- |
| Mac (Apple silicon) | `aiCall-<version>-build-<n>.dmg` |
| Windows | `aiCall-Setup-<version>-vulkan-win-x64.zip` |
| Linux | `aicall-vulkan_<version>_amd64.deb` |

See [CODE-SIGNING-POLICY.md](CODE-SIGNING-POLICY.md) for how to check a download.

**Mac:** open `aiCall-<version>-build-<n>.dmg` and drag **aiCall** into **Applications**. The app is signed
with a Developer ID and notarized by Apple, so it opens like any other app.

**Windows:** unzip `aiCall-Setup-<version>-vulkan-win-x64.zip`, run the MSI inside and approve
the administrator prompt. It installs for all users and adds Start menu and desktop shortcuts and
the firewall rule calls need.

**Linux** (x86_64, glibc 2.43 or newer; Ubuntu 22.04 and 24.04 are too old): install the
package with apt, which also installs the libraries it needs:

```
cd ~/Downloads; sudo apt install ./aicall-vulkan_<version>_amd64.deb
```

**Audio devices for App Input and Browser Input (Mac and Windows):** the first time aiCall starts
it installs its own audio devices, **aiCall App Feed**, **aiCall App Mix**, **aiCall Browser
Feed**, **aiCall Browser Mix** and **aiCall Full Mix**, so other apps can join a call (see
[Calls](#calls)). The Mac asks for your password once; Windows asks for administrator approval.
On every later start the app compares the installed devices with the copy it carries and updates
them only when they differ. **App audio driver** in Settings, Call installs or removes them by
hand. The devices are aiCall's own, so they sit beside aiVoiceTools' devices on a computer that
has both. The MSI has them as the option **App audio driver**, on by default; leave it out on a
computer with Secure Boot on (see
[Pre-release limitation: Windows with Secure Boot on](#pre-release-limitation-windows-with-secure-boot-on)).
On Linux nothing is installed: the app makes the devices itself through PipeWire while App Input
or Browser Input is on.

### Pre-release limitation: Windows with Secure Boot on

**This applies to pre-release builds only.** In pre-releases the Windows app audio driver is
test-signed, and Windows does not load a test-signed driver while Secure Boot is on. A driver
signed by Microsoft is planned before the release, and then this limitation goes away.

On a Windows computer with Secure Boot on, a pre-release loses only **App Input** and **Browser
Input** (other apps joining a call through the aiCall devices). Everything else works: hosting
and joining calls, guests, the Local guest, recording and subtitles. The app does not try to
install the driver there. Where App Input and Browser Input would be, the Call tab says
**Unavailable: Secure Boot is on**, with no Install devices button, and Settings, Call says the same
on the **App audio driver** row. If Secure Boot is off but Windows test signing is off, the message
says **Unavailable: Windows test signing is off** instead.

Only one aiCall runs at a time. Opening it again brings the open window to the front.

## The window

aiCall has one tab, **Call**. The sliders button at the top right opens **Settings** (press it
again to go back to Call), and **Help** in the bar at the bottom opens the help.

Options sit in cards with a small gray heading, and each option is one row: its switch on the
left, its name, a short gray line on what it does, and its control on the right. An option that
only matters while another is on sits indented under it and is hidden while that one is off.
Options most people never change are under **Advanced**, closed until you open it.

The bar at the bottom has **Record**, **Help** and **Open folder** (the save folder), the status
line, the microphone light, and the **Record** light, which blinks green twice a second
(**Recording**) while the call is being recorded, on the host and on every guest. After it, the
**Busy** light is gray, then green and blinking from a recording's **Stop** until its last file
is made (the recordings gathered, Clean Audio, the multitrack, mono and MP3 files, and the last
subtitles). Keep the computer on until it goes gray; hover over it for the step running now.

## Calls

The **Call** tab carries live voice between copies of aiCall (and of aiVoiceTools, which
speaks the same call protocol) on different computers, over the Internet or a local network.
Everyone in a call hears everyone else and never themselves. **Headphones are required**: there
is no echo removal, so speakers would send the others their own voices back.

**Hosting a call**

1. Turn on **Host**. The app uses port 7171 (UDP), or a new random port (10,000 to 65,535) when
   7171 is in use on this computer, asks the router to open it (UPnP, then PCP, then NAT-PMP) and finds this computer's Internet address. The port stays
   open while Host is on and closes when Host turns off or the app quits.
2. Send the address shown (like `203.0.113.5:47100/k7m2q9ab`) to the others yourself, by text
   message for example. **Copy** puts it on the clipboard. The part after the slash is a one-time
   code: a caller without it is turned away, and a new one is made each time Host turns on.
3. Turning Host on also joins you to your own call. While **Your name** is still empty, you join
   as "Host"; a name you typed is kept. To end the call, turn Host off (guests turn **Join**
   off).

Once the call is going, the arrow at the right end of the **Host a call** heading folds the card
to its Host row, as turning Host off would, but the call keeps going: the addresses, Call a
guest, App Input, Browser Input, Local guest and the recording rows hide until you press the
arrow again. Pressing **Record** folds it too, and Stop opens it again. While a take records, a
timer (H:MM:SS) at the right of the Record row shows how long it has run; after Stop it shows the
take's length. A guest's **Join a call** card has the same
arrow while in a call. Each card opens again when its call ends.

Behind a router the address shown is the outside (Internet) address. On the same local network,
most routers can't reach their own outside address from inside, so send the local address shown
under it instead (it has its own **Copy**).

If the router's own Internet address is in the range providers share among customers
(carrier-grade NAT, 100.64.0.0/10), no port can be opened and the tab says this computer can't
host; you can still join other people's calls, or call guests who wait for you (see
**When the host can't be reached** below). If the router reports a private address, or one
that differs from what the Internet sees, another router (often the provider's modem) may sit
in front of it: the tab notes this, and if callers from outside get no answer, forward the UDP
port on that one too, or turn on its bridge or passthrough mode. If the router has UPnP, PCP and
NAT-PMP turned off, forward a port on the router yourself and turn on **Use my own port** in
Settings with that port.

On Windows, the setup program adds a Windows Firewall rule ("aiCall calls") that lets
aiCall receive calls on any port. If the rule is missing, the Host a call card
says so, and calls need aicall.exe allowed in Windows Security under "Allow an app through
firewall".

**A local guest on their own headset**

A second person at the host's computer can join the call on a USB headset of their own. In the
**Host a call** card, with Host on, turn on **Local guest**, type the **Guest name** and pick the **Guest
microphone** and **Guest headphones**: the headset's own, not yours. The guest joins once Host is
on and both are chosen, and is in the sessions list like anyone calling in: their own track,
recording and level meter, and their headphones play everyone but themselves. The headset is
remembered for next time. On an audio interface the guest can share yours on other channels:
pick the guest's own mic channel and headphones pair in the lists right of **Guest microphone**
and **Guest headphones** (for example you on input 1 and outputs 3-4, the guest on input 5 and
outputs 7-8); each of you keeps your own choice. The guest's microphone and headphones can be changed during the call
and during a recording, the same way as yours; the guest's name is fixed while they are in the
call. A Bluetooth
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
what everyone sees for that sound. The level meter on the row shows what the app plays, before
Mute, so it moves while the input is muted too. These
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

On Windows the devices are a small audio driver. Until it has a Microsoft signature (pre-releases),
Windows loads it only on a computer in test mode, which Secure Boot does not allow; aiCall then
says **Unavailable: Secure Boot is on** (or that test signing is off) on the Call tab and in
Settings instead of installing it. See
[Pre-release limitation: Windows with Secure Boot on](#pre-release-limitation-windows-with-secure-boot-on).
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

**When the host can't be reached**

Only one of the two computers needs a port that can be reached from the Internet. If the host
can't be reached (a phone on cellular, or a provider that shares one address among customers),
the guest can wait for the host to call instead:

1. The guest turns on **Join**, then **Wait for host**. Like Host, this picks a port (or the one
   from **Use my own port** in Settings), asks the router to open it, and shows an address with a
   one-time code (like `203.0.113.7:51200/p3q4r5s6`) with **Copy**, plus a local address for the
   same network. The guest sends it to the host.
2. The host, with **Host** on, pastes it into **Call a guest** and presses **Call**. The line
   under it says when the guest answered, or why not.

From then on the call is the same as one the guest dialed: the guest is in the sessions list,
starts muted, records and uploads its track, chats, and can be kicked. Both computers still
prove they hold the code, so a computer that finds the guest's open port can't pose as the host.
The guest's port takes no one else once the host is in, and closes when the call ends; turning
**Wait for host** (or **Join**) off stops waiting. A host can call several waiting guests one after
another from the same row: the box clears once a call is on its way, so paste the next address
and press **Call** again; each guest keeps its own line under the row, and those already in stay
in. Others can still dial in as usual. If neither computer can be reached, no call can be made:
aiCall uses no server in the middle.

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
before sending). That hold grows by itself when packets start arriving unevenly and shrinks
again after calm stretches, so after a bad stretch (red, then yellow) the sound clears on its own
once the link is good again. Beside each **Mute** switch a meter shows that
session's live level: your own microphone on your row, each voice as heard here on the others.

On the host's computer each guest's row has a **Kick** button just right of their name. Press
it, then press **Kick now?** within a few seconds to confirm. The guest is disconnected and sees "The host
removed you from the call." Their row goes away, and the call goes on for everyone else. A
removed guest cannot join again from the same Internet address, even with the token, until you
turn Host off (turning Host on again makes a new address and token anyway). Anyone else who
joins from that same address, such as a second guest on the same home network, is refused too.
Kicking the **Local guest**, **App Input** or **Browser Input** turns its switch in the Host a
call card off; turn it on again to bring it back (seats on the host's own computer are never
refused).
If you kick a guest while recording, their voice up to that moment stays in the take: it is
taken from the call copy the host's computer keeps of each guest, so it has call quality rather
than the guest's own microphone recording. If you kick a guest after Stop while the host still
waits for their recording, the take uses their call copy instead, and the take's note says so.

Each session also has a **Volume** slider (-24 to +12 dB, 0 dB to start) to turn that person up
or down so everyone is about as loud, a **Noise Gate** slider (-50 to -30 dB, -40 dB to start),
which fades out sound quieter than its level, never above the voice itself: the gate measures
each input's noise floor and speech level as it goes, and for a quiet microphone (such as a
low line input) it opens 12 dB under that speech instead, though never closer than 6 dB to the
noise floor, so the level chosen can never take out the speech. Only the host's computer sets
them, for every session including its own; a remote sees its own. Compression is one switch for
everyone: **Compression** in Settings, Sound (2:1, never over -3 dB). It is still applied to
each person's own track, and the host's setting is used for every guest.
The host's computer remembers Volume and Noise Gate by name: when a
name it has set them for is in the call again (App Input and Browser Input included), it gets the same
settings back, even after the app restarts; a new name starts at the defaults. They apply to the live sound everyone hears, and to
each voice in the multitrack WAV (below); the single recordings keep the microphone as it was.
The light right of each Noise Gate is red while the gate fades that person's sound out and gray
while the sound passes (and while muted).

**Chat**

Under the sessions list, while you are in a call, a **Chat** box lets everyone in the call (the
host and every guest) send short text messages that everyone sees. Type in the box at the bottom
and press **Send** or Enter. Each line shows when it arrived, who wrote it and the text; long
lines wrap to the window, and the list scrolls up and down, keeping the newest line in view.
The chat grows to fill the room left in the window, so folding the cards above gives it more.
Web links (starting with `http://` or `https://`) are underlined: click one to open it in your
browser. A message can be up to 1,000 characters, on one line (line breaks become spaces, and
hidden characters that change how text shows are dropped). The window keeps the last 500 lines.
A guest can't take the name `Host` or the host's own name. The chat starts empty when you join and is
gone from the window when the call ends. A guest whose host runs an older version without chat sees a note instead of the
box; a guest on an older version stays in the call without the chat.

**Recording a call**

Host and Call Remote start a call that is not recorded, so everyone can talk first. When
everyone is ready, the host presses **Record** at the bottom of the Call tab; it turns into
**Stop**, and the others see "Recording". Each computer records its own microphone as it comes
in (48 kHz, 24-bit mono WAV), silent while muted, straight to `<time>-<name>-backup.wav`, which
is never changed afterwards for any reason; someone who joins during
the recording is recorded from then on. The host's computer also keeps a copy of each guest as
heard in the call ("call copy"), in case a guest's own recording never arrives; it stays after
the guest's own recording is in, to compare or delete by hand. Each guest's computer keeps both
sides of the call too: its own `<time>-<name>-backup.wav`, which stays after it is sent to the
host, and `<time>-<name>-incoming.wav`, the call as that guest heard it (the host, App Input,
Browser Input, local guests and the other guests, mixed as they played there; 48 kHz 24-bit
mono). The incoming copy is the ordinary call sound the guest already gets, not a better copy
sent for it, so it sounds like the call did; it is a backup only and is not sent anywhere. App
Input, Browser Input and a guest seat on the host's own computer make no incoming copy, since the
host's folder already has everything. Each recording's files go in a
folder of their own inside the save folder, named after when the recording started
(`2026-11-25 06-10-00`); on the Call tab, **Open folder** opens the last recording's folder.

**Stop** ends the recording; the call stays connected. Each guest's computer then sends its
recording to the host on its own, in 1 MB parts, each checked on arrival; a broken-off sending
picks up where it stopped, and the whole file is checked before it is kept. The **Recording**
column shows Waiting, then Saved. If a guest's recording makes no progress for 60 seconds (or the
guest leaves or gives up), the host stops waiting and uses that guest's call copy, so the take
still finishes; the take's note says so. A guest the host heard nothing of is left out, with a
note.

Hanging up (turning **Join** off) is grayed out while recording, and after Stop until the recordings are safe: for a
guest until the host has its recording, and for the host (with Host off) until every guest's
recording is saved. A guest whose recording could not be sent after five tries may hang up; its
own copy stays in its recording folder (for App Input, Browser Input and a guest seat on the host's
own computer, in the temporary staging folder the message names).

On the host, a **Finishing** row under the Host switch shows what happens after Stop: whose
recording it is waiting for, then each step on the recordings (Clean Audio, Noise Gate and
Compression, Normalize Loudness, the multitrack and mono files, the MP3, and the subtitles), with a
bar and about how long is left: for the step running now, and, when more steps follow, for all of
them ("about 30 s left (about 6 min for all steps)"). The status bar shows the same. The time left
is learned from each recording this computer finishes.

Once every recording is in, the recording's folder on the host has (`<time>` is when the
recording started):

- `<time>-<name>-backup.wav` for each session (the host, every guest, App Input and Browser
  Input): its microphone as recorded, with no Volume, Noise Gate or Compression (only the
  High-pass filter, when it is on in Settings). It is written once and never changed: every
  other file below is made from it. A guest whose name has letters outside plain ASCII
  (accents, Korean and so on) also has its session number in its file names, such as
  `<time>-<name> 3-backup.wav`, since macOS treats differently written forms of a letter as
  one file name;
- `<time>-<name>.wav` for each session: the finished voice. It starts as a copy of its backup (a
  file of its own, never read-only even when the backup is), then Clean Audio (when on), that
  session's Noise Gate and Compression as they were during the recording, and Normalize Loudness
  (when on) are applied to it, in that order;
- `<time>-<name>.srt` for each session, with **Subtitles** on in Settings: what that person
  said, from speech to text, timed to their own recording; a line with no speech under it
  (something the model made up out of silence, such as "Thank you.") is left out;
- `<time>-multi.srt`, or `<time>-mono.srt` with **Merged Mono** on (to match the mono WAV and
  MP3), with **Subtitles** and **Multi Master** on: everyone's subtitles together in time order,
  each line starting with the person's name in brackets, timed to the multitrack WAV (and the
  mono mix, which shares its clock);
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
- `<time>-chat.txt`: the call's chat, when anyone wrote in it, saved at Stop. It holds the lines
  since the call began (or since the last recording stopped; at most the last 500 before Record,
  and every line during the recording), one per message: the clock time,
  the place in the recording (`00:01:23`, or `before` for a line sent before Record), the name
  and the text.

The switches in the **Host a call** card on the Call tab, under the addresses (shown while Host is
on), choose what is made. **Multi Master** (on to start) makes the
multitrack WAV and the combined subtitles; with it off, only each person's own WAV and subtitles
are kept. **Merged Mono** makes the mono mix and shows only while Multi Master is on.
**File Cleanup** (Settings > Call, off to start) keeps only a take's main files once everything
after Stop is saved, subtitles included: with Merged Mono on, `<time>-mono.mp3` and
`<time>-mono.srt`; with Multi Master on and Merged Mono off, `<time>-multi.wav` and
`<time>-multi.srt`; every other file of the take is deleted. With Multi Master off, each
person's `<time>-<name>.wav` and `.srt` are kept and only the backups and call copies are
deleted. Nothing is deleted when a file to keep was not saved (for example, the subtitles
failed), and the Call tab says so. Off keeps every file, as before.
**Clean Audio** (off to start) runs each person's recording, the host's own included, through
the Voice Isolator once every recording is in, before anything else is made from it: background
noise, music and echo are removed and the voice is kept. It works on each `<time>-<name>.wav`, never on the backup, so the multitrack WAV and the mono mix are both made from clean
voices, and the subtitles are made from them too. It uses the GPU (the CPU without one), and the model (256 MB) is downloaded into the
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
24 dB, so room noise does not become as loud as speech. Only each `<time>-<name>.wav` (and the mono mix) is changed, never a backup and never the live call. A recording with no sound in it is left as it is; one too short to measure (under 0.4 s) keeps its level but still has its peaks held at or under -1 dBTP.
The steps after the call (the copies, Clean Audio, the Noise Gate and Compression, Normalize
Loudness, the multitrack and the mono mix) write to `aicall.log` in the app's data folder
(on Windows `%APPDATA%\aiCall\data\aicall.log`), in lines starting with `call:`:
any step that fails always, and with Settings > **Debug log** on, each step's result, time and
levels too.

The subtitles are made after Hang up opens, so the call can end while they are being made; the
Call tab says when they are saved. The speech-to-text models download by themselves while
Subtitles is on; if none is here yet at the first recording, Cohere Nano is downloaded first, and
the tab says why if there are no subtitles. The
subtitles of one take are made at a time: a take stopped while another's are still being made
waits its turn, and the model is unloaded again once the last waiting take's subtitles are
written, so the graphics card is left to calls.

**LiveStream**

**LiveStream** (off to start, at the bottom of the **Host a call** card) sends the call live to
an Icecast server of your own while you host: your voice and everyone you hear, mixed to one
mono track, as MP3 (128 kbit/s, 48 kHz). Turn it on, then fill in the rows under it:

- **Server**: the server's address and port, for example `stream.example.com:8000` (8000 when
  no port is given). A whole address such as `http://stream.example.com:8000/live` also works.
- **Mount**: where listeners find the stream, for example `/live`.
- **Username**: the server's source login, `source` unless the server set another.
- **Password**: the server's source password.

The light beside the switch is green while the stream is going out, orange while it connects,
and red when it is not streaming, with the reason under the switch (a wrong password, a mount
point already in use, a server that cannot be reached). The stream starts once your call is
open and stops when Host is turned off or LiveStream is switched off. If the connection drops,
the app tries again by itself, waiting a little longer after each failed try (up to 30 s).
The call itself never waits on the stream: when the connection is too slow, sound is left out
of the stream, never out of the call. While you type in a box, the stream keeps its old
settings; it moves to the new ones when you click away. Listeners hear the call about as you
do, with each guest's Noise Gate, Volume and Compression; muted voices are silent there too.
See [LiveStream to an Icecast server](#livestream-to-an-icecast-server) for the details.

**Sound cards**

**Microphone** and **Headphones** pick the sound cards for calls (the system's default unless
chosen). They can be changed at any time, during a call and during a recording: the call
switches to the new card at once without dropping. Your recording keeps going through the
switch; the moment between the old card closing and the new one starting is recorded as
silence, so the recording keeps its length and stays lined up with everyone else's. Cards with
another sample rate are turned into 48 kHz mono. A stereo microphone is mixed into one channel;
an audio interface with more than two inputs shows a channel list right of **Microphone** (and of
**Guest microphone**), and only that channel is heard, channel 1 unless you pick another. On a
Mac the list shows the names the interface gives its channels (the names in Audio MIDI Setup).
All of an interface's inputs are never mixed together: its loopback channels carry what the
computer plays, so the others in the call would hear themselves. The channel is kept for each
device and can be changed during a call and a recording. **Headphones** on an interface with
more than two outputs show a pair list right of them (and of **Guest headphones**): the call
plays the same mono sound on that pair only, 1-2 unless you pick another pair or **All
channels**.

**Headphone volume**, under **Headphones**, is the computer's own volume for the Headphones
device: the same level the volume keys and the system's sound settings change, so it stays set
after the app closes. The app does not change its sound to do it. On a Mac it is the device's
volume, on Windows the output's volume, and on Linux the PipeWire output's volume (through
`wpctl`, which comes with PipeWire's WirePlumber). A device the computer cannot turn up or down,
such as many audio interfaces and HDMI outputs, shows the slider grayed out: use the device's
own knob.

If the microphone or headphones in use are unplugged during a call, the call goes on with the
system's default and the You card says so in orange; once the chosen card is plugged in again,
the call goes back to it. Calls send 48 kHz mono voice, encoded with Opus.

## Settings

**Settings** opens from the sliders button at the top right; press it again to go back to
Call. Its cards are **General**,
**Sound**, **Call**, **Subtitles**, **License** and **About**.

- **General**: **Theme** (Auto, Dark, Light; Auto follows the system), **Text size**
  (Small, Default, Large, Larger: everything in the window grows or shrinks together, and a
  larger size makes the window bigger to fit), **Save folder** (where recordings go), and
  **Debug log**, which writes each call step's result, time and levels to `aicall.log`; **Open
  File** opens the log.
- **Sound**: **High-pass filter**, which takes out rumble below the voice from your microphone
  before anything else, and **Compression** (2:1, ceiling -3 dB, off to start), one switch for
  every seat of a call you host, applied to each person's own track.
- **Call**: the call port (7171 unless it is in use; **Use my own port**, default 7171, for a
  router you set up by hand) and **App audio
  driver**, which installs, updates or removes aiCall's audio devices.
- **Subtitles**: **Subtitles** (on to start) writes the `.srt` files after each recording. It
  needs a GPU: a Mac, a graphics card, or one of the few strong built-in GPUs. Without one the switch is grayed out and off, with the note "No GPU found", since
  speech to text on the CPU is slower than the recording and gets words wrong. When the device
  is set to the CPU (`"device": "cpu"` in the settings file, or `AICALL_DEVICE=cpu`), the switch
  is grayed out too, with the note "The device is set to the CPU", and no subtitles are made; it
  keeps its setting for when the GPU is used again. While
  it is on, **Speech-to-text model** shows the model and whether it is downloaded, with
  **Download** (and **Cancel** while it downloads). The model is **Cohere 2B (Faster/Accurate)** (4.3 GB, the
  most accurate); both Cohere models download by themselves while Subtitles is on (Cohere Nano,
  915 MB, first), and Nano makes the subtitles until 2B is downloaded. A model is fetched once.
  A language Cohere does not write (set in the settings file) uses Whisper Large v3 (translations). The
  language is found on its own, and the text is tidied (repeated phrases, fillers such as "uh" and "um", doubled
  words).
- **License** and **About**: the license, the version, build and commit, and Donate.

## Where things are kept

- Settings: `~/Library/Application Support/aiCall/settings.toml` (Windows
  `%APPDATA%\aiCall\data`, Linux `~/.local/share/aicall`)
- The Clean Audio and speech-to-text models: the `models` folder beside it
- Recordings: the save folder (Settings, General), one folder for each take
- The LiveStream password, once typed: `livestream-password.txt` in the same folder as the
  settings, readable by you only (see
  [LiveStream to an Icecast server](#livestream-to-an-icecast-server))

To remove the app completely, delete it from Applications and delete the
`~/Library/Application Support/aiCall` folder.

## Advanced topics

### LiveStream to an Icecast server

LiveStream sends the call to an Icecast server you run or rent; the app never runs a server
itself. It connects the way Icecast 2.4 and later expect a source: an HTTP `PUT` to the mount
point with your username and password (Basic login), `Content-Type: audio/mpeg` and these
stream details:

- `ice-name`: the app's name and "LiveStream"
- `ice-public: 0`, so the server does not list the stream in public directories
- `ice-audio-info`: 1 channel, 48000 Hz, 128 kbit/s

If the server does not take `PUT` (an older Icecast), the app tries the older `SOURCE` request
once. Only plain connections are made (no `https`), so use the server's plain source port,
usually 8000. On the server, the source password is `<source-password>` in `icecast.xml`, or a
`<mount>` of its own with `<username>` and `<password>` for one mount point only.

What goes out is the same mix you hear plus your own voice as the others hear it, so it is
mono 48 kHz like the call, encoded as MP3 by the app's own encoder at 128 kbit/s. When the app
has nothing new to send for a moment (a headphone card was lost), it sends silence, so the
server keeps the stream open.

The password is kept in `livestream-password.txt` in the app's data folder, readable by your
user only; it is never in the settings file and never written to the log. Emptying the
Password box deletes the file. Each connect, drop and retry is written to `aicall.log`
(in lines starting with `call:`): problems always, the rest with Settings > **Debug log** on.

### Running a second copy

A second, separate copy (for trying a new version beside the everyday one) starts with the
`AICALL_HOME` variable naming a folder: its settings, log and recordings go there, its title says
"(separate copy)", and it runs alongside the everyday copy. It uses the standard models folder
(or the one `AICALL_MODELS` names). For example, in PowerShell:
`$env:AICALL_HOME = "C:\test-home"; .\aicall.exe`; on a Mac:
`AICALL_HOME=~/test-home /Applications/aiCall.app/Contents/MacOS/aicall`.

## Future features

Planned for later, not in the app yet.

- **IPv6 calls:** Host would listen on IPv6 as well as IPv4 and show both addresses, so a guest
  can paste either. With IPv6 there is no address sharing (NAT), so more computers could host,
  but most home routers and phone carriers block incoming IPv6 until it is allowed. IPv4 stays
  the fallback. Calls are IPv4 only for now.

## License

aiCall is licensed under MIT + Commons Clause (see [LICENSE](LICENSE)), with Take Two Partners, LLC as
licensor and copyright holder. The Clean Audio and speech-to-text model weights come under their own
licenses, listed in Credits below.

## Credits

- **Voice isolation (Clean Audio):** the
  [Voice Isolator](https://github.com/inworld-ai/voice-isolator) models by Inworld AI
  ([Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0), weights and code; notice
  in [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md#inworld-voice-isolator-notice)). The weights are downloaded from
  Hugging Face when first needed. The engine is our own, written in Rust on ggml, and its output
  matches the reference implementation's.
- **Speech to text (Subtitles):** Cohere Transcribe 2 by Cohere, Apache 2.0
  ([2B](https://huggingface.co/CohereLabs/cohere-transcribe-2.0),
  [Nano](https://huggingface.co/CohereLabs/cohere-transcribe-2.0-nano); notice in
  [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md)), and for other languages OpenAI's
  [Whisper](https://github.com/openai/whisper) large-v3 (MIT). The app downloads their own
  published weights from Hugging Face, not a copy converted by someone else, and reads them with
  our own engines, written in Rust on ggml.
- **Tensor library:** [ggml](https://github.com/ggml-org/ggml) (MIT), from the tree in
  [Breeze-TTS-2.cpp](https://github.com/HoppouAI/Breeze-TTS-2.cpp) by HoppouAI (Apache License
  2.0), with the changes listed in
  [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md#changes-to-breeze-tts-2cpp).
- **Other open source parts:** listed with their licenses in
  [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).
- **Voice codec:** [Opus](https://opus-codec.org) (BSD).
- **MP3 encoder:** our own, written in Rust from the published MPEG-1 Audio standard
  (ISO/IEC 11172-3, Layer III), using the standard's own Huffman code and filter bank tables.
