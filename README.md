# Unix — Voice Assistant (Android, Kotlin — no Python)

A real installable Android app. Tap the mic, say a command, Unix acts on
your phone and talks back. This replaces the old Pydroid/Python script
with native code that can actually touch your device.

## What it can do right now
- 🎤 Tap-to-talk voice input (Android's built-in speech recognizer)
- 🔊 Talks back out loud (Text-to-Speech)
- 🔋 "What's my battery" → real battery %, charging status
- 🕐 "What time is it" / "What's the date"
- 📺 "Open YouTube" / "Open WhatsApp" / "Open Maps" / "Open Camera" / "Open Gmail"
- 📞 "Call" / "Dial" → opens the phone dialer
- 🌐 "Search for ___" / "Google ___" → opens a web search
- ⚙️ "Open settings"
- Friendly fallback reply for anything it doesn't recognize yet

## How to build it (one-time setup)
You need **Android Studio** (free, from developer.android.com) on a
Windows/Mac/Linux computer — Android apps can't be compiled on the
phone itself.

1. Install Android Studio, open it.
2. Choose **Open** and select this `UnixAssistant` folder.
3. Let Android Studio sync Gradle (it will auto-download everything
   the first time — needs internet, takes a few minutes).
4. Plug your Android phone in via USB with **USB debugging** enabled
   (Settings → About phone → tap "Build number" 7 times → Developer
   options → USB debugging), or use an emulator.
5. Click the green ▶ **Run** button. Unix installs and launches on
   your phone.
6. First launch: tap **Allow** when it asks for microphone access.

Prefer a shareable file instead of running from Android Studio?
**Build → Build App Bundle(s)/APK(s) → Build APK(s)** gives you an
installable `.apk` you can send to the phone directly.

## Project structure
```
UnixAssistant/
├── app/
│   ├── build.gradle.kts              # app dependencies & SDK versions
│   └── src/main/
│       ├── AndroidManifest.xml       # permissions + app entry point
│       ├── java/com/unix/assistant/
│       │   ├── MainActivity.kt       # the "conversation loop" — listens, shows, speaks
│       │   └── CommandProcessor.kt   # decides what each command means & does it
│       └── res/
│           ├── layout/activity_main.xml   # the screen (mic button, chat log)
│           └── values/                    # colors, theme, strings
├── build.gradle.kts                  # project-level Gradle config
└── settings.gradle.kts
```

**MainActivity.kt** is the loop: mic tap → speech-to-text →
`CommandProcessor.process()` → speak the reply → wait for next tap.
**CommandProcessor.kt** is the "brain": one `when` block matching
keywords to actions. Adding a new command later = adding one more
branch there.

## Honest limitations of this version
- **Tap-to-talk, not always-listening.** True "Hey Unix" wake-word
  detection that listens 24/7 in the background is a bigger, battery-
  heavier feature (needs a foreground service + wake-word engine like
  Porcupine). Good phase-2 addition once this base app feels solid.
- **Doesn't type inside other apps.** Real "type this for me like a
  human" control of other apps requires an **Accessibility Service**
  — a sensitive permission Android locks down hard because malware
  abuses it too. Worth adding once you're comfortable with the app
  and want to go further; happy to build that as a separate module.
- **App-opening list is curated**, not universal — it currently knows
  YouTube, WhatsApp, Maps, Camera, Gmail, Settings, dialer, and web
  search. Easy to extend: add a package name in `CommandProcessor.kt`.

## Suggested next steps
1. Get this building and running on your phone first.
2. Add more commands to `CommandProcessor.kt` (e.g. flashlight,
   Wi-Fi toggle, alarms, Spotify).
3. Once solid, tackle the wake-word "always listening" upgrade.
4. Then, if you still want it, the Accessibility Service for typing
   into other apps — this is the most powerful but also the most
   sensitive piece, worth doing last and carefully.
