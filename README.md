<p align="center">
  <h1 align="center">🎤 NarrateClaude</h1>
  <h3 align="center">Talk to your Mac. It talks back. In your own voice. Zero internet.</h3>
  <p align="center"><em>🪴 Step one of an ambient-computing journey. Work while playing. The keyboard is optional.</em></p>
  <p align="center">
    <a href="https://github.com/nicedreamzapp/NarrateClaude/actions/workflows/ci.yml"><img src="https://img.shields.io/github/actions/workflow/status/nicedreamzapp/NarrateClaude/ci.yml?branch=main&style=for-the-badge&logo=githubactions&logoColor=white&label=CI&labelColor=1f2328" alt="CI"></a>
    <a href="https://github.com/nicedreamzapp/NarrateClaude/stargazers"><img src="https://img.shields.io/github/stars/nicedreamzapp/NarrateClaude?style=for-the-badge&logo=github&color=f5c542&labelColor=1f2328" alt="GitHub stars"></a>
    <a href="https://scorecard.dev/viewer/?uri=github.com/nicedreamzapp/NarrateClaude"><img src="https://img.shields.io/ossf-scorecard/github.com/nicedreamzapp/NarrateClaude?label=OpenSSF%20Scorecard&style=for-the-badge&labelColor=1f2328" alt="OpenSSF Scorecard"></a>
    <a href="https://github.com/sponsors/nicedreamzapp"><img src="https://img.shields.io/github/sponsors/nicedreamzapp?style=for-the-badge&logo=githubsponsors&color=ea4aaa&labelColor=1f2328&label=%E2%9D%A4%20Sponsor" alt="Sponsor"></a>
    <img src="https://img.shields.io/badge/🎙️_Speak-To_Your_Mac-orange?style=for-the-badge" alt="Speak">
    <img src="https://img.shields.io/badge/🔊_Listen-In_Your_Voice-blueviolet?style=for-the-badge" alt="Listen">
    <img src="https://img.shields.io/badge/🪴_Ambient-Computing-ff69b4?style=for-the-badge" alt="Ambient">
    <img src="https://img.shields.io/badge/🔒_Privacy-100%25_Local-success?style=for-the-badge" alt="Local">
    <img src="https://img.shields.io/badge/💻_macOS_·_Linux_·_Windows-whisper.cpp-lightgrey?style=for-the-badge" alt="macOS, Linux, Windows">
    <img src="https://img.shields.io/badge/✈️_Works-On_A_Plane-9cf?style=for-the-badge" alt="Offline">
    <a href="LICENSE"><img src="https://img.shields.io/badge/📜_MIT-Free_Forever-yellow?style=for-the-badge" alt="MIT"></a>
    <a href="https://discord.gg/ZdSqgAxUW"><img src="https://img.shields.io/discord/1497121921580404818?label=NiceDreamzApps&logo=discord&color=5865F2&style=for-the-badge" alt="Join the NiceDreamzApps Discord"></a>
  </p>
</p>

## 🎙️ What we actually settled on: press, talk, get your answer

**Honest update, December 2026.** We built the always-listening version, and it works. After living with it, this is what we like most, and it isn't magic. It's the dictation already built into your computer:

| Your computer | Press this to talk |
|---|---|
| 🍎 **Mac** | **Control, Control** (tap it twice) |
| 🪟 **Windows** | **Windows key + H** |

1. Click into the box where you type to Claude.
2. Press the shortcut and talk.
3. Press it again to turn the mic off, then hit Enter.
4. Go do something else. Read the answer when it's ready, or have the [`speak-on-stop`](dictation/bin/speak-on-stop) hook read it to you.

**Why not always listening?** It gets frustrating when your AI hears everything going on in the room. We tried filters for whose voice it is and whether a line was meant for the computer. They help, but your own voice talking to your family still sounds like you. An on/off switch solves it: when you turn the mic on, you're talking to the AI. When it's off, you're not.

**What we want next:** an earpiece with a mic button. The answer gets read into your ear when it's ready. When you want to say something back, you press the button, talk, and press it again, and that's your next prompt, the same as if you had typed it into the box. The rest of the time the mic is off, and you're not stuck sitting at a computer. We haven't built that yet. If you have, [tell us about it](https://github.com/nicedreamzapp/NarrateClaude/issues).

*Mac: turn it on once in System Settings → Keyboard → Dictation, and set the shortcut to Control twice. It also turns itself off after 30 seconds of silence. Privacy: these are Apple's and Microsoft's own tools, not ours. Windows voice typing sends your speech to Microsoft's online service. The hands-free loop below does its listening on your own machine.*

**Everything below is the hands-free version.** It's still here, and it still works if you want a mic that's always on.

<a id="what"></a>
<picture><source media="(max-width: 610px), (min-width: 768px) and (max-width: 895px)" srcset="https://raw.githubusercontent.com/nicedreamzapp/NarrateClaude/199733aa09966e26fff5afdd4e0a3b035d56d144/assets/readme/s01-banner-m.svg"><source media="(max-width: 1149px)" srcset="https://raw.githubusercontent.com/nicedreamzapp/NarrateClaude/199733aa09966e26fff5afdd4e0a3b035d56d144/assets/readme/s01-banner-mid.svg"><img src="https://raw.githubusercontent.com/nicedreamzapp/NarrateClaude/199733aa09966e26fff5afdd4e0a3b035d56d144/assets/readme/s01-banner.svg" width="100%" alt="01. What it is and what I built. A hands-free voice loop for Claude Code on macOS"></picture>
<picture><source media="(max-width: 610px), (min-width: 768px) and (max-width: 895px)" srcset="https://raw.githubusercontent.com/nicedreamzapp/NarrateClaude/199733aa09966e26fff5afdd4e0a3b035d56d144/assets/readme/s01-r1-m.svg"><source media="(max-width: 1149px)" srcset="https://raw.githubusercontent.com/nicedreamzapp/NarrateClaude/199733aa09966e26fff5afdd4e0a3b035d56d144/assets/readme/s01-r1-mid.svg"><img src="https://raw.githubusercontent.com/nicedreamzapp/NarrateClaude/199733aa09966e26fff5afdd4e0a3b035d56d144/assets/readme/s01-r1.svg" width="100%" alt="Speak. Apple&#x27;s speech engine transcribes on-device. Listen. Replies are spoken back in your own cloned voice. Zero internet. No cloud, works on a plane."></picture>

**NarrateClaude is a hands-free voice loop for Claude Code on macOS, Linux and Windows: it transcribes your speech on your own machine with [whisper.cpp](https://github.com/ggml-org/whisper.cpp), types it into the `claude` session, and speaks the replies with the local [Piper](https://github.com/OHF-Voice/piper1-gpl) voice, or whatever voice you plug into `~/.local/bin/speak`. Everything is open source and runs offline.**

**Proof:** there is no demo video or screenshot in the repo yet. What is here is the working code (listed below), a test suite that runs on all three OSes in CI, and an engineering log, [`BARGE_IN_ATTEMPTS.md`](BARGE_IN_ATTEMPTS.md), that records eight echo-cancellation attempts with what failed, why, and the measured results (for example 58 dB offline echo reduction for WebRTC AEC3 vs 29.5 dB for Speex, and the live barge-in trials behind 2.0).

| Part | File |
|---|---|
| 🎧 Listener: mic → voice activity detection → a whisper.cpp server it keeps loaded (f16 model, Silero VAD inside). Pauses while the computer is talking, unless barge-in is on | [`dictation/voice/stt.py`](dictation/voice/stt.py) |
| 🖥️ Session: runs `claude` in a pty the loop owns (ConPTY on Windows) and types each sentence into it. Works in any terminal | [`dictation/voice/session.py`](dictation/voice/session.py) |
| 🔊 Default voice: Piper TTS, used when you have no `speak` of your own | [`dictation/voice/speak.py`](dictation/voice/speak.py) |
| 🍎 Optional Apple-speech listener for `--apple` (the original v1 listener) | [`dictation/src/Listen.swift`](dictation/src/Listen.swift) |
| 🔁 Supervisor: respawn loop, 3-second window watchdog, pipes listener → filters → injector | [`dictation/bin/dispatch`](dictation/bin/dispatch) |
| ⌨️ Terminal.app mode (macOS): types each sentence into the bound Terminal window via AppleScript, cuts off any speech that is playing, drops noise and fragments | [`dictation/bin/inject`](dictation/bin/inject) |
| 🎛️ Control CLI (`setup`, `start`, `stop`, `status`, `toggle`, `tail`, `uninstall`) with a launcher gate | [`dictation/bin/dictation`](dictation/bin/dictation) |
| 🖱️ One-click launcher: opens Terminal, starts `claude`, binds the mic to that window | [`narrative-claude.sh`](narrative-claude.sh) |
| 🙉 "Was that for me?" filter: `claude tune out` / `tune in` mute, pet-talk regexes, and a local LLM judge that fails open | [`dictation/filter/relevance.py`](dictation/filter/relevance.py) |
| 👤 Voiceprint filter and enrollment script (Terminal.app mode, see Known limits) | [`dictation/filter/filter.py`](dictation/filter/filter.py), [`enroll.py`](dictation/filter/enroll.py) |
| 🔊 Claude Code Stop hook that reads the last reply aloud | [`dictation/bin/speak-on-stop`](dictation/bin/speak-on-stop) |
| 🎭 The always-narrate persona | [`CLAUDE.md`](CLAUDE.md) |
| 🗣️ Barge-in (2.0, macOS, opt-in): WebRTC AEC3 echo canceller plus a gate that learns the room, so you can talk over the voice to stop it | [`dictation/voice/bargein.py`](dictation/voice/bargein.py) |
| 📐 Research and experiment logs for the 2.0 barge-in work | [`BARGE_IN_ATTEMPTS.md`](BARGE_IN_ATTEMPTS.md), [`EXPERIMENT_PLAN.md`](EXPERIMENT_PLAN.md), [`RESEARCH_2026_05_21.md`](RESEARCH_2026_05_21.md) |

**Upstream, not mine:** [whisper.cpp](https://github.com/ggml-org/whisper.cpp) and OpenAI's Whisper weights, [Silero VAD](https://github.com/snakers4/silero-vad), [Piper](https://github.com/OHF-Voice/piper1-gpl) and its lessac voice, [PortAudio](https://www.portaudio.com/) via [python-sounddevice](https://github.com/spatialaudio/python-sounddevice), [pywinpty](https://github.com/andfoy/pywinpty), Apple's Speech framework (`SFSpeechRecognizer`, only for `--apple`), [Claude Code](https://github.com/anthropics/claude-code) by Anthropic, [Resemblyzer](https://github.com/resemble-ai/Resemblyzer) for voiceprints, [MLX](https://github.com/ml-explore/mlx) running Meta's Llama-3.2-3B as the relevance judge, and [Pocket TTS](https://github.com/kyutai-labs/pocket-tts) by Kyutai for my cloned voice. Full list in [`CREDITS.md`](CREDITS.md).

> ## 🧩 You're looking at the **EARS + MOUTH** of a three-repo local-first ambient-computing stack
>
> Pair it with its sibling repos for the full experience:
>
> | 🎤 **THIS REPO** | 🤖 **claude-code-local** | 🌐 **browser-agent** |
> |:---:|:---:|:---:|
> | **EARS + MOUTH** | **BRAIN** | **HANDS** |
> | Talk to your Mac, hear it reply in your own cloned voice — 100% on-device | Runs local AI (Gemma / Llama / Qwen) + Claude Code | Drives a real Brave browser via Chrome DevTools |
> | *You are here* 👈 | 🔗 [**github.com/nicedreamzapp/claude-code-local**](https://github.com/nicedreamzapp/claude-code-local) | 🔗 [**github.com/nicedreamzapp/browser-agent**](https://github.com/nicedreamzapp/browser-agent) |
>
> 👉 **[See how all three fit together below](#-the-complete-local-first-stack)**

<img src="https://raw.githubusercontent.com/nicedreamzapp/NarrateClaude/199733aa09966e26fff5afdd4e0a3b035d56d144/assets/readme/s01-rule.svg" width="100%" alt="">


<a id="ohm"></a>
<picture><source media="(max-width: 610px), (min-width: 768px) and (max-width: 895px)" srcset="https://raw.githubusercontent.com/nicedreamzapp/NarrateClaude/199733aa09966e26fff5afdd4e0a3b035d56d144/assets/readme/s02-banner-m.svg"><source media="(max-width: 1149px)" srcset="https://raw.githubusercontent.com/nicedreamzapp/NarrateClaude/199733aa09966e26fff5afdd4e0a3b035d56d144/assets/readme/s02-banner-mid.svg"><img src="https://raw.githubusercontent.com/nicedreamzapp/NarrateClaude/199733aa09966e26fff5afdd4e0a3b035d56d144/assets/readme/s02-banner.svg" width="100%" alt="02. Ohm and the short version. The same voice loop, in any browser"></picture>
<picture><source media="(max-width: 610px), (min-width: 768px) and (max-width: 895px)" srcset="https://raw.githubusercontent.com/nicedreamzapp/NarrateClaude/199733aa09966e26fff5afdd4e0a3b035d56d144/assets/readme/s02-r1-m.svg"><source media="(max-width: 1149px)" srcset="https://raw.githubusercontent.com/nicedreamzapp/NarrateClaude/199733aa09966e26fff5afdd4e0a3b035d56d144/assets/readme/s02-r1-mid.svg"><img src="https://raw.githubusercontent.com/nicedreamzapp/NarrateClaude/199733aa09966e26fff5afdd4e0a3b035d56d144/assets/readme/s02-r1.svg" width="100%" alt="Ohm. Any browser can do it now. Ohm is a separate project. Private. No cloud, no API bills, no one listening in."></picture>

### 🌐 New — Ohm: the same voice loop, in any browser

> **You don't need this Mac to talk to me anymore. Any browser does it now.**
>
> *Ohm is a separate project. Its code is not in this repo.*

The local-first voice loop you'll see below was the first version — wake-word on the Mac, all on-device. **Ohm** is the next step: a private chat panel I host on my own infrastructure that I can hit from any browser, on any device. Type a question. Hit a 🔊 Narrate toggle. The reply comes back **out loud, in your own cloned voice**, through whatever browser I'm in.

How it works under the hood (zero cloud-AI cost):

- **Browser** → hits a small VPS that proxies the chat
- **VPS** → forwards the message through a self-hosted web bridge to my Mac mini at home
- **Mac mini** → runs Claude Code on my own Max plan and answers
- **Reply** → pipes back through the same bridge to a local TTS server cloning my voice
- **Audio** → streams back as a `.wav` and plays in the browser

No big tech cloud. No paid AI API. The Max plan is already paid; nothing else costs anything per call. **Ambient computing means the computer is around you, not in front of you** — phone, laptop, car browser — same agent, same voice, same ease.

> 🪴 *NarrateClaude is the on-device version. Ohm is the everywhere version. They share the same voice clone and the same philosophy: own your ears, own your mouth, own your AI.*


### ✨ TL;DR

> 💬 **You:** *"Hey, read my project notes and tell me what's important."*
>
> 🔊 **Your Mac (in your own cloned voice):** *"Sure — opening the notes file now... Looks like the auth migration is the priority. You've got 12 TODOs across 4 files, and 3 of them are marked urgent. Want me to walk through the urgent ones?"*
>
> 💬 **You:** *"Yeah, start with the first one."*
>
> 🔊 **Your Mac:** *"Alright, pulling it up..."*

**That whole conversation happens without touching the internet.** 🔒 No cloud. No API bills. No one listening in. Works on a plane. Works in a vault. Works when your Wi-Fi dies.

Your voice goes into [whisper.cpp](https://github.com/ggml-org/whisper.cpp), running Whisper on your own machine at full precision, listening continuously. The text gets typed into Claude Code, which you can point at a local AI model on your Mac with [claude-code-local](https://github.com/nicedreamzapp/claude-code-local). The model's reply comes out through a cloned copy of **your own voice**. And the mic is smart enough to not listen to itself talking — so there's no weird feedback loops.

It's Siri, if Siri was actually private, actually smart, and actually sounded like you.

<img src="https://raw.githubusercontent.com/nicedreamzapp/NarrateClaude/199733aa09966e26fff5afdd4e0a3b035d56d144/assets/readme/s02-rule.svg" width="100%" alt="">


<a id="why"></a>
<picture><source media="(max-width: 610px), (min-width: 768px) and (max-width: 895px)" srcset="https://raw.githubusercontent.com/nicedreamzapp/NarrateClaude/v2.0.0/assets/readme/s03-banner-m.svg"><source media="(max-width: 1149px)" srcset="https://raw.githubusercontent.com/nicedreamzapp/NarrateClaude/v2.0.0/assets/readme/s03-banner-mid.svg"><img src="https://raw.githubusercontent.com/nicedreamzapp/NarrateClaude/v2.0.0/assets/readme/s03-banner.svg" width="100%" alt="03. Why I built this. Ambient computing starts here, and what is new in 2.0"></picture>
<picture><source media="(max-width: 610px), (min-width: 768px) and (max-width: 895px)" srcset="https://raw.githubusercontent.com/nicedreamzapp/NarrateClaude/v2.0.0/assets/readme/s03-r1-m.svg"><source media="(max-width: 1149px)" srcset="https://raw.githubusercontent.com/nicedreamzapp/NarrateClaude/v2.0.0/assets/readme/s03-r1-mid.svg"><img src="https://raw.githubusercontent.com/nicedreamzapp/NarrateClaude/v2.0.0/assets/readme/s03-r1.svg" width="100%" alt="Ambient computing. The computer is around you, not in front of you. Work while playing. The keyboard is optional. New in 2.0. Talking Stick mode: interrupt it mid-sentence."></picture>

> 💭 **I'm tired of being hunched over a screen with a mouse in my hand.**

Look at how we actually compute in 2026. We're glued to desks. 🪑 Backs curved into question marks. 🖱️ Wrists inflamed from clicking a tiny plastic puck thousands of times a day. 👀 Eyes locked 18 inches from a glowing rectangle for 8+ hours. We buy **$1,500 "ergonomic" chairs** to patch the damage the rest of the furniture is doing to us. We buy standing desks. We buy split keyboards. We buy wrist braces. Carpal tunnel and hunched shoulders are so normal we don't even flag them anymore.

### 🚨 Something is wrong with the shape of this.

I think this era is going to look weird in a few years — the same way pay phones and fax machines look weird now. **Screens-and-mice-as-the-only-interface is ending.** Not tomorrow, not for everyone, but soon. And I want to be one of the people building what comes next instead of waiting for someone else to ship it.

### 🪴 Ambient computing means: the computer is *around* you, not *in front of* you.

You don't sit down at a workstation and stop living. You **go about your life**, and when you need the computer, you just talk to it. 🗣️ It hears you wherever you are. 🔊 It answers in a voice that feels like yours — because it *is* yours, cloned from your actual speech. 🤖 It handles the task. And then it gets quiet again until you need it again.

### 🎨 You know what that unlocks? **Work while playing.**

- 🚶 Walk around the house while your Mac writes code for you
- 🍳 Debug a production issue while you're making dinner
- 🏞️ Take notes on a walk and have your voice clone read back the highlights when you get home
- 🧘 Do actual stretching in the middle of a work session without losing your flow
- 👶 Hold your kid and still ship the feature

**The keyboard and mouse stop being the interface.** 🎙️ Your voice becomes the interface. Your environment becomes the interface. The screen becomes **optional** — something you glance at when you want to see the details, not a pane of glass you're chained to for 8 hours a day.

> 💡 **I believe if you can work while playing, you should.** Work doesn't have to mean sitting still and suffering. It can mean *moving*, *living*, existing in the world while the machines do their part.

### 🌱 This is the first step

NarrateClaude is still just the first tooth on the gear. It gets an on-device speech engine talking to a local LLM on your machine in a loop that stays **100% private**. It proves a voice-first interface to a real coding environment isn't just possible — it's *usable*. (I'm using it right now, as I write this, without touching a keyboard for long stretches.)

But the north star is bigger than one mode on one Mac. It's a full ambient-computing stack where **screens are optional, typing is optional, sitting in one place is optional** — and the only thing that isn't optional is that **your data and your voice never leave your house**. 🔒

That's the bet. **Want to build it with me?** 🤝


### 🪄 New in 2.0: "Talking Stick" mode

> 🗣️ **Talk over it to stop it.** Start talking while your Mac is mid-reply and the voice stops, it hears what you said, and that goes to Claude as your next line.

Up to 1.0 NarrateClaude was half-duplex. You talk, then it talks, then you talk, and anything you said while it was talking got dropped. In 2.0 the mic stays open while the voice plays. WebRTC's AEC3 echo canceller (from the `livekit` wheel) subtracts the exact WAV that `afplay` is playing from the mic, and a gate that learns your room decides when what is left is you talking. When it fires, the voice stops, the last 1.5 s of cleaned audio goes to the endpointer so your first words survive, and the session sends Escape plus your sentence. The code is [`dictation/voice/bargein.py`](dictation/voice/bargein.py).

**Turn it on (macOS):**

```bash
# once: add the echo canceller to the installer's venv (a prebuilt wheel, nothing to compile)
~/.local/share/narrateclaude/venv/bin/pip install -r ~/NarrateClaude/dictation/voice/requirements-bargein.txt
NARRATE_BARGE_IN=2 narrate-claude
```

It is off by default. With it off, the listener behaves exactly like it did before. If the echo canceller can't load, or what is playing isn't a WAV it can read, it falls back to the old behavior and stays deaf while the voice talks. It never feeds uncancelled playback to speech to text.

**What I measured** (M5 MacBook Pro, built-in speakers and mic, empty office, my cloned voice talking over Kokoro replies):

- Echo alone: 0 false barge-ins, on 20 s of silence plus 3 full replies (about 50 s), and 0 in the synthetic tests.
- Live double-talk: 9 of 10 trials stopped the voice, 0.16 to 0.39 s after I started talking (one took 1.09 s). The miss and the slow one were both a quiet "no, the other one". No assistant words showed up in any transcript.
- Replaying those room recordings as one session: 11 of 12 hits, median 0.14 s, and the same 11 of 12 with the mic 20 dB quieter.

**Limits right now:**

- macOS only, and only voices that play a WAV through `afplay` (the built-in Piper voice, Kokoro). Chatterbox streams through ffplay, so it stays half-duplex for now.
- Talking over the first ~0.3 s of a reply can pick up the voice's opening words.
- Talking right as a new reply starts can send an empty clip to whisper.
- Speech still going when the 15 s barge-in window ends is dropped.
- A loud fan or HVAC hum can push the trigger level too high.

Tuning knobs (`NARRATE_BARGE_FLOOR_DB`, `NARRATE_BARGE_MARGIN_DB`, `NARRATE_BARGE_FRAMES`, `NARRATE_BARGE_HOLDOFF_MS`, `NARRATE_BARGE_DEBUG=1`) are documented at the top of `bargein.py`; barge-ins are logged to `dictation/state/bargein.log`. The pull request with the full test write-up is [#14](https://github.com/nicedreamzapp/NarrateClaude/pull/14).

### 📜 The receipts

It took eight logged attempts to get here, each with what worked, what didn't, and why:

- 📐 **[`EXPERIMENT_PLAN.md`](EXPERIMENT_PLAN.md)**: the original plan. Architecture diagram, phases, success metrics for each phase.
- 🧪 **[`BARGE_IN_ATTEMPTS.md`](BARGE_IN_ATTEMPTS.md)**: every barge-in attempt with what worked, what didn't, and *why*. Apple's voice processing I/O did not hold up (attempts 1 and 5). WebRTC AEC3 with a gate worked live in a separate Swift build (attempt 7), and attempt 8 is what shipped in 2.0: the same echo canceller in the Python voice loop, with a gate that learns each room.

### 🔭 What's next

The things I still want to try on top of this: a voice activity detector conditioned on your enrolled voiceprint so only *you* can interrupt it (the first version misfired live and is switched off until it's retrained), a learned end-of-turn model to replace the silence timer, barge-in for streamed voices like Chatterbox, and the long shot, a full-duplex audio model fine-tuned on your voice and your own TTS. The 128 GB of unified memory on the M5 Max this is built on is what makes that last one possible on one machine.

<img src="https://raw.githubusercontent.com/nicedreamzapp/NarrateClaude/199733aa09966e26fff5afdd4e0a3b035d56d144/assets/readme/s03-rule.svg" width="100%" alt="">


<a id="how"></a>
<picture><source media="(max-width: 610px), (min-width: 768px) and (max-width: 895px)" srcset="https://raw.githubusercontent.com/nicedreamzapp/NarrateClaude/199733aa09966e26fff5afdd4e0a3b035d56d144/assets/readme/s04-banner-m.svg"><source media="(max-width: 1149px)" srcset="https://raw.githubusercontent.com/nicedreamzapp/NarrateClaude/199733aa09966e26fff5afdd4e0a3b035d56d144/assets/readme/s04-banner-mid.svg"><img src="https://raw.githubusercontent.com/nicedreamzapp/NarrateClaude/199733aa09966e26fff5afdd4e0a3b035d56d144/assets/readme/s04-banner.svg" width="100%" alt="04. How it works. What it feels like, and the diagram"></picture>
<picture><source media="(max-width: 610px), (min-width: 768px) and (max-width: 895px)" srcset="https://raw.githubusercontent.com/nicedreamzapp/NarrateClaude/199733aa09966e26fff5afdd4e0a3b035d56d144/assets/readme/s04-r1-m.svg"><source media="(max-width: 1149px)" srcset="https://raw.githubusercontent.com/nicedreamzapp/NarrateClaude/199733aa09966e26fff5afdd4e0a3b035d56d144/assets/readme/s04-r1-mid.svg"><img src="https://raw.githubusercontent.com/nicedreamzapp/NarrateClaude/199733aa09966e26fff5afdd4e0a3b035d56d144/assets/readme/s04-r1.svg" width="100%" alt="On-device. Your voice goes nowhere. It stays on your Mac. Your own voice. The reply is your cloned voice. $0. With a local model there are no monthly fees."></picture>

### 🤔 Wait, What?

### 🎯 The simple version
Most "AI voice assistants" — even the ones you're thinking of right now — send your voice to a server, wait for that server to transcribe it, wait for another server to think about it, wait for a third server to turn the answer back into audio, and then play it. **Every step leaves your house.** Every step costs money. Every step stops working the second your Wi-Fi drops.

NarrateClaude doesn't do that. It runs **whisper.cpp on your own machine**: open source, free, fast, private, on Mac, Linux and Windows. This project wraps it in a smart listener that runs continuously and ties it to a local AI brain and your own cloned voice. Push a button, start talking, and your Mac becomes a genuine conversation partner that never phones home.

### 🧱 What it connects to
By default, NarrateClaude is the *voice* half of a bigger setup: **[claude-code-local](https://github.com/nicedreamzapp/claude-code-local)** — which runs Claude Code (the AI coding tool) against a local AI model on your Mac. Together they mean you can *talk to Claude Code*, have it *narrate what it's doing* through your speakers, and never leak a single keystroke, file path, or voice sample to the cloud.

But the listening side is general-purpose — it'll drive **any** command-line tool that lives in a Terminal window. Want to talk to a local database? Your text editor? A custom shell script? Same pipeline works.


### 🎬 What It Feels Like

```
┌──────────────────────────────────────────────────────────────┐
│                                                              │
│   1. 🖱️  You double-click the app                            │
│      ↓                                                       │
│   2. 🪟  A Terminal window pops open with Claude Code        │
│      ↓                                                       │
│   3. 🎙️  The mic icon lights up (listening...)              │
│      ↓                                                       │
│   4. 💬  You speak naturally: "Check my email for urgent"   │
│      ↓                                                       │
│   5. ⏸️  You stop talking for ~2.5 seconds                  │
│      ↓                                                       │
│   6. ✨  Your words appear in the Terminal automatically    │
│      ↓                                                       │
│   7. 🧠  Claude reads them and starts working               │
│      ↓                                                       │
│   8. 🔊  Claude speaks the answer — in YOUR cloned voice    │
│      ↓                                                       │
│   9. 🎙️  Mic comes back on, ready for your next thing       │
│      ↓                                                       │
│   ♾️   Loop forever, hands never touch the keyboard          │
│                                                              │
└──────────────────────────────────────────────────────────────┘
```

No hotword. No "Hey Claude." Just talk. When you're done talking, stop. When the answer comes, listen. When you want to say something else, start talking again. The mic is smart enough to pause itself while your Mac is speaking so it doesn't accidentally hear its own voice and start replying to itself.


### 🌈 Why This Is A Big Deal

| | 😴 **Cloud Voice AI** (Alexa, Siri, Google, ChatGPT Voice) | 🚀 **NarrateClaude** |
|---|---|---|
| 🎙️ **Your voice goes to…** | Their servers | Nowhere. Stays on your Mac. |
| 🧠 **AI thinking happens on…** | Their servers | Your Mac, when `claude` points at a local model |
| 🔊 **The voice you hear is…** | Some stranger's synthesized voice | **Your own cloned voice** |
| ✈️ **Works on a plane?** | ❌ No Wi-Fi = no assistant | ✅ Yes, forever |
| 💰 **Monthly cost** | $$ API fees / subscriptions | **$0. Forever.** (with a local model) |
| 🔒 **Privacy** | Whatever their privacy policy says today | **Absolute** |
| 🎧 **Trained on your data?** | Maybe. Probably. Who knows. | **Never.** |
| 🛑 **Company can shut it off?** | Yes | No — it's just your Mac |

> 💡 **The crazy part:** Apple has been shipping the on-device speech engine that makes this possible with macOS for *years*. Almost nobody is wrapping it for continuous use with a local LLM. You're looking at one of the first projects that does. 🦄


### 🔁 How The Magic Works (The Pretty Diagram)

```
┌─────────────────────────────────────────────────────────────────┐
│                     YOUR MACBOOK 💻                             │
│                                                                 │
│    🎙️  Your voice                                               │
│         │                                                       │
│         ▼                                                       │
│    🎧 listen  (listens continuously, on this machine)           │
│       • whisper.cpp, Metal GPU on Apple Silicon                 │
│       • ~1 second of silence = you're done talking              │
│       • Pauses itself while the computer talks (no feedback!)   │
│         │                                                       │
│         ▼                                                       │
│    ⌨️  Types your words into the claude session                 │
│         │                                                       │
│         ▼                                                       │
│    🤖 Claude Code (running locally, no cloud!)                  │
│         │                                                       │
│         ▼                                                       │
│    ⚡ Local AI brain on your chip (Gemma, Llama, etc.)          │
│         │                                                       │
│         ▼                                                       │
│    🔊 Speaks the reply  (in YOUR cloned voice)                  │
│         │                                                       │
│         ▼                                                       │
│    👂 You hear it                                               │
│         │                                                       │
│         └──────────────► and you keep talking                   │
│                                                                 │
│           🔒 NOTHING LEAVES THIS BOX. EVER. 🔒                  │
└─────────────────────────────────────────────────────────────────┘
```

<img src="https://raw.githubusercontent.com/nicedreamzapp/NarrateClaude/199733aa09966e26fff5afdd4e0a3b035d56d144/assets/readme/s04-rule.svg" width="100%" alt="">


<a id="setup"></a>
<picture><source media="(max-width: 610px), (min-width: 768px) and (max-width: 895px)" srcset="https://raw.githubusercontent.com/nicedreamzapp/NarrateClaude/199733aa09966e26fff5afdd4e0a3b035d56d144/assets/readme/s05-banner-m.svg"><source media="(max-width: 1149px)" srcset="https://raw.githubusercontent.com/nicedreamzapp/NarrateClaude/199733aa09966e26fff5afdd4e0a3b035d56d144/assets/readme/s05-banner-mid.svg"><img src="https://raw.githubusercontent.com/nicedreamzapp/NarrateClaude/199733aa09966e26fff5afdd4e0a3b035d56d144/assets/readme/s05-banner.svg" width="100%" alt="05. Setup and run. The five-minute version"></picture>
<picture><source media="(max-width: 610px), (min-width: 768px) and (max-width: 895px)" srcset="https://raw.githubusercontent.com/nicedreamzapp/NarrateClaude/199733aa09966e26fff5afdd4e0a3b035d56d144/assets/readme/s05-r1-m.svg"><source media="(max-width: 1149px)" srcset="https://raw.githubusercontent.com/nicedreamzapp/NarrateClaude/199733aa09966e26fff5afdd4e0a3b035d56d144/assets/readme/s05-r1-mid.svg"><img src="https://raw.githubusercontent.com/nicedreamzapp/NarrateClaude/199733aa09966e26fff5afdd4e0a3b035d56d144/assets/readme/s05-r1.svg" width="100%" alt="3 commands. Clone, make runnable, set up. One click. Or use the one-click launcher. Mic permission. Grant it once."></picture>

### 📋 What you need first

- 💻 **macOS** (Apple Silicon or Intel), **Linux**, or **Windows 10/11**
- 🛠️ **A C++ compiler** on macOS and Linux, to build whisper.cpp: `xcode-select --install` on a Mac, `build-essential` on Linux (cmake comes along automatically if you don't have it). Windows uses whisper.cpp's official build, no compiler needed.
- 🐍 **Python 3.9+** (3.10+ on Windows), and on Linux the PortAudio library for the mic (`sudo apt install libportaudio2`)
- 🎤 **A microphone** (built-in is fine)
- 🤖 **[Claude Code](https://github.com/anthropics/claude-code)** installed, so `claude` runs in your terminal
- 🤖 **[claude-code-local](https://github.com/nicedreamzapp/claude-code-local)**, the local AI coding side of the setup. Optional but highly recommended. Without it, `claude` talks to Anthropic's servers, so the "zero internet" part only holds with a local model.

### 🚀 Install in one line

macOS and Linux:

```bash
curl -fsSL https://raw.githubusercontent.com/nicedreamzapp/NarrateClaude/main/install.sh | bash
```

Windows (PowerShell):

```powershell
irm https://raw.githubusercontent.com/nicedreamzapp/NarrateClaude/main/install.ps1 | iex
```

It clones to `~/NarrateClaude` (`NARRATE_DIR`), then sets up the voice loop in `~/.local/share/narrateclaude` (`%LOCALAPPDATA%\narrateclaude` on Windows, `NARRATE_DATA`):

- **whisper.cpp v1.9.5**, built from source with Metal on Apple Silicon (CUDA on Linux when `nvcc` is there), or the official Windows build
- **the speech model**, full precision f16, picked for your memory: `large-v3-turbo` with 8 GB or more, `small.en` with 4 to 8 GB, `base.en` below that (`NARRATE_WHISPER_MODEL` overrides)
- **Silero VAD** and the **Piper** voice `en_US-lessac-high`
- a Python venv with Piper and the mic library

Every download is pinned to a fixed version and checked by sha256. `--skip-model` (Windows: `$env:NARRATE_SKIP_MODEL = "1"`) installs without downloading models. It links `narrate-claude` into `~/.local/bin` (`KIT_BIN_DIR`), creates `~/.local/bin/speak` with the Piper voice only if you have no `speak` yet, and prints the optional Stop-hook snippet. It never edits `~/.claude/settings.json`.

Uninstall (keeps the downloaded models; `--purge` deletes them and the clone):

```bash
curl -fsSL https://raw.githubusercontent.com/nicedreamzapp/NarrateClaude/main/uninstall.sh | bash
curl -fsSL https://raw.githubusercontent.com/nicedreamzapp/NarrateClaude/main/uninstall.sh | bash -s -- --purge
```

```powershell
irm https://raw.githubusercontent.com/nicedreamzapp/NarrateClaude/main/uninstall.ps1 | iex
```

(on Windows, set `$env:NARRATE_PURGE = "1"` first to purge). Manual install: [docs/install.md](docs/install.md).

### 🔊 Your voice

**Out of the box:** the installer's `~/.local/bin/speak` uses Piper, a local open-source voice. Nothing to set up.

**Chatterbox Turbo (optional, macOS):** `export NARRATE_TTS=chatterbox` makes the built-in `speak` stream through a local Chatterbox Turbo server, with the expressive tags and `{.4}` / `{fast:…}` shorthand from `CLAUDE.md`. It needs `ffplay` (from ffmpeg) and the [explain-as-podcast](https://github.com/hershykoh/explain-as-podcast) Claude Code plugin installed, whose venv (`~/.local/share/explain-as-podcast/venv`) and voices it uses. Without them `speak` falls back to Piper, which strips the markup. Details: [docs/configuration.md](docs/configuration.md#chatterbox-voice-speakpy).

**Your own cloned voice:** replace `~/.local/bin/speak` with any script that takes text as its arguments and plays it (Pocket TTS, your own clone, anything offline). Yours always wins; the installer never overwrites it. The listener mutes itself while a player like `afplay`, `aplay`, `paplay`, `pw-play` or `ffplay` is running, so play through one of those (`NARRATE_MUTE_PROCS` changes the list).

### 🎤 Grant microphone permission

The first time you run it, your OS asks for Microphone access for your terminal app. **Approve it.** (`--apple` on a Mac also asks for Speech Recognition.)

### ⚠️ Known limits (2.0)

- **Two ways to run on macOS.** The default opens Apple Terminal (AppleScript typing, as in v1). `narrate-claude --here` works in any terminal app, and is how it runs on Linux and Windows.
- **Barge-in is opt-in and macOS only.** Without `NARRATE_BARGE_IN=2` the mic is muted while the voice plays, so anything you say during a reply is dropped. With it on, it only works for voices that play a WAV through `afplay` (Piper, Kokoro), not Chatterbox, and it has the edge cases listed under [New in 2.0](#-new-in-20-talking-stick-mode).
- **Very short commands get dropped.** Anything under 3 words is ignored unless it ends in `?` or is a common short reply ("yes", "no", "okay", "stop", "do it", "go ahead" and a few more), so other one or two word lines won't go through.
- **The voiceprint filter is Terminal-mode only.** Once you enroll a voiceprint, the whisper listener hands it each sentence's audio in Terminal.app mode; `--here` sessions don't run it yet.
- **The relevance judge is optional.** It auto-starts a local MLX Llama server on port 8190, but only if `~/.local/mlx-server/bin/python` exists (a Python with `mlx_lm` installed). If that isn't there or the model isn't downloaded, every line passes.
- **Open bugs we'd love help with:** a fake "Okay" typed in from keyboard noise ([#16](https://github.com/nicedreamzapp/NarrateClaude/issues/16)), a line occasionally sent twice when the relevance judge times out ([#17](https://github.com/nicedreamzapp/NarrateClaude/issues/17)), and the listener sometimes needing the Terminal window in front ([#18](https://github.com/nicedreamzapp/NarrateClaude/issues/18)). Each issue has the details and a repro.


### 🏃 Run It

### 🖱️ The one-click way

```bash
narrate-claude            # macOS: a fresh Apple Terminal window running claude, mic bound to it
narrate-claude --here     # any terminal, macOS or Linux: claude runs right here inside the loop
narrate-claude --apple    # macOS: Apple's speech engine instead of whisper.cpp
```

On Linux `--here` is the default, and on Windows `narrate-claude` (a `.cmd` in `~\.local\bin`) always works this way. When `claude` exits, the mic and whisper.cpp go with it. In Terminal mode, closing the window stops the listener within seconds.

Want a **Dock-friendly double-clickable icon**? See the [`.app` bundle recipe](#optional-wrap-it-in-a-app-bundle) below.

### 🔧 The manual way (for tinkerers)

```bash
# Bind to the current Claude Code Terminal window
~/NarrateClaude/dictation/bin/dictation setup

# Start listening (start is refused unless this variable names an
# authorized launcher, so a stray call can't turn on your mic)
NARRATE_DICTATION_LAUNCHER="NarrativeClaude.app" ~/NarrateClaude/dictation/bin/dictation start

# See what it's hearing
~/NarrateClaude/dictation/bin/dictation tail

# Stop listening
~/NarrateClaude/dictation/bin/dictation stop

# Toggle on/off (needs the same variable when it turns on)
NARRATE_DICTATION_LAUNCHER="NarrativeClaude.app" ~/NarrateClaude/dictation/bin/dictation toggle
```

### <a name="optional-wrap-it-in-a-app-bundle"></a>📦 Optional: wrap it in a `.app` bundle

If you want a Dock-friendly icon you can double-click from Finder:

```bash
APP=~/Desktop/NarrativeClaude.app
mkdir -p "$APP/Contents/MacOS"
ln -sf ~/NarrateClaude/narrative-claude.sh "$APP/Contents/MacOS/NarrativeClaude"
cat > "$APP/Contents/Info.plist" <<'PLIST'
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
    <key>CFBundleIdentifier</key>          <string>com.you.narrativeclaude</string>
    <key>CFBundleName</key>                <string>Narrative Claude</string>
    <key>CFBundleDisplayName</key>         <string>Narrative Claude</string>
    <key>CFBundleExecutable</key>          <string>NarrativeClaude</string>
    <key>CFBundleVersion</key>             <string>1.0</string>
    <key>CFBundleShortVersionString</key>  <string>1.0</string>
    <key>CFBundlePackageType</key>         <string>APPL</string>
    <key>NSHighResolutionCapable</key>     <true/>
    <key>LSMinimumSystemVersion</key>      <string>12.0</string>
</dict>
</plist>
PLIST
```

🎨 Want a custom icon? Drop a `.icns` file at `$APP/Contents/Resources/AppIcon.icns` and add `<key>CFBundleIconFile</key><string>AppIcon</string>` to the plist.

<img src="https://raw.githubusercontent.com/nicedreamzapp/NarrateClaude/199733aa09966e26fff5afdd4e0a3b035d56d144/assets/readme/s05-rule.svg" width="100%" alt="">


<a id="hood"></a>
<picture><source media="(max-width: 610px), (min-width: 768px) and (max-width: 895px)" srcset="https://raw.githubusercontent.com/nicedreamzapp/NarrateClaude/199733aa09966e26fff5afdd4e0a3b035d56d144/assets/readme/s06-banner-m.svg"><source media="(max-width: 1149px)" srcset="https://raw.githubusercontent.com/nicedreamzapp/NarrateClaude/199733aa09966e26fff5afdd4e0a3b035d56d144/assets/readme/s06-banner-mid.svg"><img src="https://raw.githubusercontent.com/nicedreamzapp/NarrateClaude/199733aa09966e26fff5afdd4e0a3b035d56d144/assets/readme/s06-banner.svg" width="100%" alt="06. Under the hood and troubleshooting. Why it behaves the way it does"></picture>
<picture><source media="(max-width: 610px), (min-width: 768px) and (max-width: 895px)" srcset="https://raw.githubusercontent.com/nicedreamzapp/NarrateClaude/199733aa09966e26fff5afdd4e0a3b035d56d144/assets/readme/s06-r1-m.svg"><source media="(max-width: 1149px)" srcset="https://raw.githubusercontent.com/nicedreamzapp/NarrateClaude/199733aa09966e26fff5afdd4e0a3b035d56d144/assets/readme/s06-r1-mid.svg"><img src="https://raw.githubusercontent.com/nicedreamzapp/NarrateClaude/199733aa09966e26fff5afdd4e0a3b035d56d144/assets/readme/s06-r1.svg" width="100%" alt="2.5 s of unchanged text ends a sentence. 5 min preventive listener respawn. 20 s of silence marks it wedged."></picture>

### 🎭 The "Always Narrating" Brain

There's a small file at the root of this repo called `CLAUDE.md`. It tells your local AI: **"Every reply must be spoken out loud. Narrate what you're doing in real time. Don't just sit there silently."**

That's the rule that makes the whole thing feel *alive*. Without it, the AI would do its work silently and only speak at the end, which feels weird and slow. With it, the AI narrates every step — *"Okay, I'm opening the file now... found 12 TODOs... let me look at the urgent ones..."* — so you're never wondering if it's thinking or frozen.

The one-click launcher starts `claude` inside `~/NarrateClaude`, so Claude Code picks this file up as project instructions. If you're running [claude-code-local](https://github.com/nicedreamzapp/claude-code-local), the `Narrative Gemma.command` launcher injects this file automatically. If you're running a different setup, point your own system-prompt flag at `~/NarrateClaude/CLAUDE.md` and you're good.


### 🤓 For the Curious — Under the Hood

> Skip this section if you just want it to work. Keep reading if you like knowing *why*.

### 🎙️ How it knows you stopped talking

The listener cuts the mic audio into sentences with a small voice activity detector: speech starts when the sound rises a few times above the room's noise floor, and ends after about a second below it. The noise floor is the quietest moment of the last five seconds, so a fan or a hum becomes the new baseline instead of "talking". Each sentence goes to a whisper.cpp server that stays loaded, and whisper.cpp's own Silero VAD drops anything that isn't speech, so clicks and room noise never turn into text.

### 🔁 The mic pauses itself so the AI doesn't talk to itself

When your Mac speaks the reply out loud, that sound comes out of your speakers, bounces around the room, and hits your microphone. Without special handling, the listener would hear *"Okay, I'm opening the file now..."*, transcribe it, and treat it as *your* next command — infinite feedback loop.

Fix: the listener watches for the voice playing (the Piper voice flags itself, and players like `afplay` are spotted by name) and **auto-pauses** while it plays. The moment the audio stops, the mic comes back on. Clean handoff every time.

### 🛡️ It's production-hardened, not a demo

Running continuous speech recognition for hours is a different problem from running it for 30 seconds in a demo. In `--apple` mode, Apple's speech engine can get stuck, leak memory, or degrade over time. NarrateClaude defends against all of that:

- 🚨 **Wedge detection** — if the listener's audio queue grows too big without progress, or audio keeps arriving but the engine goes silent for 20 seconds, it assumes the speech engine is hung and exits. A supervisor restarts it fresh.
- 🔄 **Preventive recycling** — every 5 minutes the listener exits cleanly and respawns. Stops slow degradation before it starts.
- 🎯 **Strict window binding** — the dictation is tied to a specific Terminal window by window ID. If that window closes, the listener stops within ~5 seconds. No orphaned listeners.
- 🔐 **Launch gating** — the start command refuses to run unless called by an authorized launcher (protects against random processes or typos unexpectedly turning on your mic).

### ⚙️ Everything is tunable

Environment variables for when you want to fiddle:

| Knob | Default | What it does |
|---|---:|---|
| `NARRATE_WHISPER_MODEL` | by RAM | `large-v3-turbo`, `small.en`, `base.en`, `tiny.en`, or a path to a ggml `.bin` |
| `NARRATE_WHISPER_LANG` | `en` | Spoken language (`auto` to detect; use a multilingual model) |
| `LISTEN_SILENCE_SEC` | 1.0 | Silence that ends a sentence |
| `LISTEN_MAX_UTTER_SEC` | 60 | Hard cap on a single utterance (seconds) |
| `NARRATE_BARGE_IN` | `1` | `1`: a new sentence stops the voice and sends Escape first. `2` (macOS): also keep listening while the voice talks, so talking over it stops it |
| `NARRATE_STT` | `whisper` | `apple` for the Swift listener in Terminal mode |
| `LISTEN_STABILITY_SEC` | 2.5 | `--apple` only: how long the text must stop changing |
| `LISTEN_MAX_SESSION_SEC` | 300 | `--apple` only: clean respawn every N seconds |
| `LISTEN_DEBUG` | `0` | `--apple` only: noisy diagnostic logging |


### 🧪 Something Not Working?

### 🎤 No mic input

macOS: **System Settings → Privacy & Security → Microphone**, enable your terminal app (and **Speech Recognition** too for `--apple`). Windows: **Settings → Privacy → Microphone**. Linux: check that `libportaudio2` is installed. Then start it again. `dictation/state/whisper-server.log` shows what whisper.cpp loaded.

### 🪟 "Couldn't find a Terminal window running claude" during setup

In the default Mac mode, make sure Claude Code is running in **Apple's Terminal.app** (the injector uses Terminal-specific AppleScript), then run `dictation setup` from *inside* that window. In any other terminal, use `narrate-claude --here`, which runs Claude in its own session and needs no AppleScript.

### 🔁 Listener keeps exiting and restarting

Check the error log:

```bash
cat ~/NarrateClaude/dictation/state/dictation.log.stderr
```

Most common cause: Microphone permission (or, for `--apple`, Speech Recognition) was revoked or never granted.

### 🎤 Just want to check the mic is working at all

```bash
cd ~/NarrateClaude/dictation/src
swiftc -O MicProbe.swift -o /tmp/micprobe
/tmp/micprobe
# Say "HELLO HELLO HELLO" out loud. You should see non-zero numbers scroll by.
```

If the numbers stay at zero, macOS isn't letting the process access the mic — fix the permission first.

<img src="https://raw.githubusercontent.com/nicedreamzapp/NarrateClaude/199733aa09966e26fff5afdd4e0a3b035d56d144/assets/readme/s06-rule.svg" width="100%" alt="">


<a id="-the-complete-local-first-stack"></a>
<picture><source media="(max-width: 610px), (min-width: 768px) and (max-width: 895px)" srcset="https://raw.githubusercontent.com/nicedreamzapp/NarrateClaude/199733aa09966e26fff5afdd4e0a3b035d56d144/assets/readme/s07-banner-m.svg"><source media="(max-width: 1149px)" srcset="https://raw.githubusercontent.com/nicedreamzapp/NarrateClaude/199733aa09966e26fff5afdd4e0a3b035d56d144/assets/readme/s07-banner-mid.svg"><img src="https://raw.githubusercontent.com/nicedreamzapp/NarrateClaude/199733aa09966e26fff5afdd4e0a3b035d56d144/assets/readme/s07-banner.svg" width="100%" alt="07. Contributing, the stack and credits. Three sibling repos and a Discord"></picture>
<picture><source media="(max-width: 610px), (min-width: 768px) and (max-width: 895px)" srcset="https://raw.githubusercontent.com/nicedreamzapp/NarrateClaude/199733aa09966e26fff5afdd4e0a3b035d56d144/assets/readme/s07-r1-m.svg"><source media="(max-width: 1149px)" srcset="https://raw.githubusercontent.com/nicedreamzapp/NarrateClaude/199733aa09966e26fff5afdd4e0a3b035d56d144/assets/readme/s07-r1-mid.svg"><img src="https://raw.githubusercontent.com/nicedreamzapp/NarrateClaude/199733aa09966e26fff5afdd4e0a3b035d56d144/assets/readme/s07-r1.svg" width="100%" alt="EARS + MOUTH. This repo, with claude-code-local as brain and browser-agent as hands. MIT licensed. Use it however you want."></picture>

### 🤝 Contributing

PRs and issues super welcome, especially if you want to:

- 🔊 **Add a TTS recipe** — Piper, local ElevenLabs, MLX-TTS, Kyutai Moshi, or any other offline voice synthesizer that slots into `~/.local/bin/speak`
- 🗣️ **Barge-in for more voices and OSes**: 2.0 handles WAVs played through `afplay` on macOS; streamed voices like Chatterbox, Linux and Windows are open
- 🐛 **Just tell me what's broken** — open an issue with the contents of `dictation/state/dictation.log` attached

Small PRs welcome. Huge PRs welcome. Ideas-with-no-code welcome.

### Running the tests

The suite in [`tests/`](tests/) runs on Linux or macOS with no mic, no GPU, no model download and no network (whisper-server and Piper are faked, and a stub stands in for `claude`). Resemblyzer and the MLX judge are faked, and the bash scripts run against a temp copy of `dictation/`, so nothing touches your real `state/` or Terminal windows.

```bash
python3 -m venv .venv && .venv/bin/pip install -r requirements-dev.txt
.venv/bin/python -m pytest
```

CI ([`.github/workflows/ci.yml`](.github/workflows/ci.yml)) runs the same suite on Ubuntu with Python 3.9 and 3.13, and on macOS, where it also compiles `Listen.swift` and `MicProbe.swift` with `swiftc`. It also installs the real thing on Linux, macOS and Windows and runs [`tests/e2e_voice.py`](tests/e2e_voice.py): Piper speaks sentences into WAV files, whisper.cpp must hear them, and a stub `claude` in the loop's pty must receive them, with no mic and no speakers.


### 🧩 The Complete Local-First Stack

`NarrateClaude` is the **ears and mouth** — the listener, the injector, the cloned-voice pipeline. It's one of three sibling repos that together form a **local-first ambient computing stack** that never sends a keystroke, a voice clip, or a page load to the cloud. Each piece stands alone; together they're the full setup.

```
      🎤 NarrateClaude         🤖 claude-code-local          🌐 browser-agent
      ─────────────────        ────────────────────         ──────────────────
      EARS + MOUTH             BRAIN                        HANDS
      (this repo)              ────────────────────         ──────────────────
      ─────────────────        MLX + Gemma / Llama     →    Chrome DevTools
      whisper.cpp STT    →     Anthropic API server         iframes + Shadow DOM
      continuous listener      Tool-call parser (×3)        Brave browser control
      pty session inject       Code mode, prompt cache      Snapshot + click + type
      cloned-voice TTS         Narrative Gemma launcher     ──────────────────
      ─────────────────        ────────────────────         🔗 github.com/
      🔗 github.com/           🔗 github.com/                nicedreamzapp/
      nicedreamzapp/           nicedreamzapp/                browser-agent
      NarrateClaude            claude-code-local
      (this repo)
```

| What you want | Clone |
|---|---|
| 🎙️ Just the continuous on-device dictation pipeline (any CLI target) | Just this repo |
| 🎤 Talk to Claude Code and hear it narrate back in your own voice | This repo **+** [`claude-code-local`](https://github.com/nicedreamzapp/claude-code-local) |
| 🌐 Talk to a local AI that can drive Claude Code **and** a real browser | All three |
| 🪴 Full ambient-computing stack on one Mac, 100% on-device | All three |

### Why two repos instead of one bundle

**Focus.** The listening pipeline is a general-purpose macOS dictation tool — it'll drive any Terminal-based CLI, not just Claude Code. The brain side is a full local-AI server with its own architecture and roadmap. Smooshing them together would mean two teams of contributors stepping on each other and a vendored-copy drift problem. Separate repos = separate focus = clean contribution surface for each.

Think of it as hi-fi audio gear: the speakers and the amplifier are separate components, each great on its own, and together they make a system.


### 🔗 Sibling Projects (Quick Links)

- 🤖 [**claude-code-local**](https://github.com/nicedreamzapp/claude-code-local) — The local AI brain NarrateClaude was originally built to talk to. Run Claude Code against a local Gemma / Llama / Qwen model with zero cloud calls. Ships the `Narrative Gemma.command` launcher that loads the narration persona on the model side.
- 🌐 [**browser-agent**](https://github.com/nicedreamzapp/browser-agent) — Drives a real Brave browser via Chrome DevTools Protocol using the same local AI setup. Add it to the stack when you want the model to navigate the web for you.


### 🧭 Other ways to do this

Voice on the Mac has a lot of good people working on it. If you want to build your own loop, or swap a piece of this one:

- **[whisper.cpp](https://github.com/ggml-org/whisper.cpp)** runs OpenAI's Whisper locally and fast on Apple Silicon. NarrateClaude's default speech engine since v2, strong on accents and technical words.
- **[RealtimeSTT](https://github.com/KoljaB/RealtimeSTT)** is a low-latency speech-to-text library with voice activity detection and wake words built in. Good if you want a listener in Python.
- **[mlx-audio](https://github.com/Blaizzy/mlx-audio)** does text-to-speech, speech-to-text and speech-to-speech on MLX. Plenty of voices to plug into `~/.local/bin/speak`.


### 🙏 Credits

- 🍎 **Apple** — `SFSpeechRecognizer` is a legitimately good on-device speech engine that's been sitting in macOS for years, mostly unused by the indie AI scene. Thanks for shipping it.
- 🎤 **[Pocket TTS](https://github.com/kyutai-labs/pocket-tts)** by Kyutai — the cloned-voice synthesizer I use on the output side. Any compatible TTS works, but this is what I reach for.
- 🤖 **Anthropic + Claude Code** — the AI coding tool this voice loop was built to talk to


### 💬 Community

Builders running, contributing to, or hacking on `NarrateClaude`, `claude-code-local`, and `browser-agent` hang out in a small Discord. Quiet, builder-tone, no bots.

<p align="center">
  <a href="https://discord.gg/ZdSqgAxUW"><img src="https://img.shields.io/discord/1497121921580404818?label=Join%20NiceDreamzApps%20on%20Discord&logo=discord&color=5865F2&style=for-the-badge" alt="Join the NiceDreamzApps Discord"></a>
</p>

👉 **[discord.gg/ZdSqgAxUW](https://discord.gg/ZdSqgAxUW)**


<p align="center">
  <strong>📜 MIT License</strong> — Use it however you want. Fork it. Build on it. Ship it in your own product.<br><br>
  ⭐ <strong>If this helped you talk to your Mac instead of typing at it, leave a star.</strong> ⭐<br><br>
  <sub>Built with love on an M5 Max by <a href="https://github.com/nicedreamzapp">@nicedreamzapp</a></sub>
</p>

<img src="https://raw.githubusercontent.com/nicedreamzapp/NarrateClaude/199733aa09966e26fff5afdd4e0a3b035d56d144/assets/readme/s07-rule.svg" width="100%" alt="">

---

**More from me:** [Claude Code Local](https://github.com/nicedreamzapp/claude-code-local), Claude Code on your own computer when your usage runs out · [MLX models on Hugging Face](https://huggingface.co/divinetribe) · [all my projects](https://github.com/nicedreamzapp)

<!-- ND-MORE:START -->

---

### More from Nice Dreamz LLC

This project is one of many open source tools, apps and hardware builds from Nice Dreamz LLC.

**[See every project and app →](https://nicedreamzwholesale.com/software/)** · [This project's page](https://nicedreamzwholesale.com/software/narrateclaude/) · [Local AI models](https://nicedreamzwholesale.com/software/local-ai-models/) · [Work with me](https://nicedreamzwholesale.com/software/work-with-me/) · [claude-code-local](https://github.com/nicedreamzapp/claude-code-local)

<!-- ND-MORE:END -->
