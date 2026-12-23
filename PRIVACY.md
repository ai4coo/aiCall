# Privacy

aiCall runs on your own computer. It has no account, no sign-in, no ads, no analytics and no usage
reports. Nothing you record or make is sent anywhere by the app, except the call audio, chat
messages and recordings you choose to share in a call (see [Calls](#calls)) and a LiveStream you
switch on.

## What stays on your computer

- Your recordings: each take's WAV and MP3 files, and the subtitles (`.srt`) made from them on this
  computer, in the save folder you chose. The speech to text runs on this computer; no audio is
  sent anywhere to make the subtitles.
- Settings, the downloaded Clean Audio and speech-to-text models and the log file (`aicall.log`), all in the app's own
  folders (see [Where things are kept](README.md#where-things-are-kept)).

## What goes over the internet

- **Hugging Face:** the first time **Clean Audio** is needed, the app downloads the Voice Isolator
  model from [Hugging Face](https://huggingface.co). The request asks only for the model files.
  Like any download, Hugging Face sees your computer's internet address. Their own
  [privacy policy](https://huggingface.co/privacy) covers what they do with that. In the same way,
  while **Subtitles** is on (or when you download a model ahead of time in Settings), the app downloads
  the Cohere Transcribe 2 speech-to-text models (Cohere Nano first, then Cohere 2B) from Hugging Face,
  NVIDIA's Parakeet 0.6B v3 for 16 east and north European languages, and OpenAI's Whisper Large v3 for
  other languages Cohere does not write.
- **Calls:** only while you host or join a call (see below).
- **LiveStream:** only when you switch it on while hosting a call, the app sends the call's mixed
  sound (your voice and everyone you hear) as MP3 to the Icecast server address you typed, with
  the username and password you gave it. That server is yours or one you rent; it is not ours, and
  whoever runs it can hear and keep the stream. The connection is plain HTTP (not encrypted), so
  use it only with a server you trust. The password stays in a file in the app's folder, readable
  by your user only, and is never written to the log.
- **Links you click:** the Donate heart and QR code open PayPal, and the model link in Help opens
  Hugging Face, in your browser. The app itself sends nothing to either.

The app does not check for updates. Once the Clean Audio and Subtitles models are downloaded (or if
you use neither), the app needs the internet only for calls and LiveStream.

## Calls

Calls go straight between the computers in the call. There is no call server of ours in between,
and we never see or keep the audio.

- **Hosting:** when you turn on **Host** (or, as a guest, **Wait for host**), the app asks your
  router to open a UDP port (7171, or a random one when 7171 is in use; by UPnP, then PCP, then
  NAT-PMP) unless you set your own port in Settings, and asks public STUN servers
  (`stun.l.google.com` and `stun.cloudflare.com`) for this computer's Internet address. The STUN
  servers see your Internet address and nothing else. The port closes when Host (or Wait for
  host) turns off, when the call ends, or when the app quits.
- **Who can join:** only someone who has the address you sent them, including its one-time code.
  A new code is made each time Host turns on.
- **Encryption:** call audio, names and recordings travel encrypted (QUIC with TLS), and both ends
  prove they hold the same one-time code before anything else is sent.
- **What the others get:** the people in the call hear your microphone, see the name you typed and
  see the chat messages you send. When the host records, the chat is saved with the take.
  When the host records a call, each guest's own recording of their microphone is sent to the
  host when the recording stops, and the host's computer keeps everyone's recordings.

## The microphone

The microphone is used only while you are in a call, and only the device you chose (and, for a
Local guest, the guest's headset). Your system asks your permission the first time.

## Audio devices

On the Mac and on Windows the app installs its own audio devices (aiCall App Feed, App Mix,
Browser Feed, Browser Mix and Full Mix) so other apps can join a call; on Linux it makes them in
PipeWire only while App Input or Browser Input is on. They carry sound only between apps on this
computer and send nothing anywhere. See [Calls](README.md#calls) for how to remove them.

## Changes

If a later version changes any of this, this page will say so with that release. This page was
updated for 0.6.7, which adds the Parakeet model for subtitles (0.6.2 moved subtitles to the Cohere models, 0.5.13 added LiveStream, 0.5.10 subtitles
made on this computer, and 0.5.8 the call chat and Wait for host).

Questions: open an issue on this repository.
