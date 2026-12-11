# Night-Story-Maker
Play, Make and share interactive stories.

<img width="1080" height="2340" alt="Screenshot_20261211_042758" src="https://github.com/user-attachments/assets/9e6edb90-33b7-4ab4-a3e1-7663257578a1" />


<img width="1080" height="2340" alt="Screenshot_20261211_042812" src="https://github.com/user-attachments/assets/b6407a8b-51a2-4964-bca3-ecb91ef59a0b" />

<img width="1080" height="2340" alt="Screenshot_20261211_042758" src="https://github.com/user-attachments/assets/e830ab26-db1f-406c-935e-a76a4a99c29d" />


Disclaimer: Vibeslop

Write and play choice-based stories on your phone. Write scenes, link them with choices, and let those choices raise or lower stats like Hunger or Humanity. Then switch to Player mode and the editor disappears: it's just you, the story and the choices. There's even a small AI that runs on the phone itself to help you write when you're stuck. No internet needed once it's downloaded. It's like Choice of Games, but you're the one writing it, on ya phone!

What you need

• An Android phone running Android 8.0 or newer.
• A 64-bit phone for the writing helper. Everything else works on any phone.
• Around 700 MB free if you want the writing helper.
• Android Studio on a PC, or Code on the Go on your phone, to build the app.

Building

With Android Studio

1. Open the NightStoryMaker folder in Android Studio.
2. Let the Gradle sync finish. The first one downloads a lot, so give it a few minutes.
3. Plug in your phone with USB debugging on and hit Run. Or use Build → Generate APKs and install the APK yourself.

With Code on the Go

1. Make sure online mode is on (Preferences → Build and Run, --offline unchecked). The AI library isn't in CoGo's offline repo.
2. Create a new Empty Activity project in Kotlin with the package com.nightstory.maker.
3. Copy the files from NightStoryMaker-CoGo into the project and swap in the provided app/build.gradle.kts.
4. Replace ic_launcher_foreground.xml in bothdrawable and drawable-v24, or you'll keep the template's icon.
5. Build and run.

Writing

• Write is where your scenes live. Each scene has a title, some text and its choices. Leave a blank line between paragraphs.
• Every choice picks which scene it leads to, how it changes stats, and optionally what it requires (for example, Hunger at least 3). Locked choices still show up, greyed out, so the player knows what they're missing.
• A scene with no choices is an ending.
• Story & stats lets you rename the story, pick the opening scene and make your own stats. (Don't want stats at all?) Untick Use stats in this story and it becomes a pure story. Your stats are kept in case you turn them back on.
• Play from here jumps straight into the scene you're editing, so you don't have to play from the start every time.

Writing helper

• In Write, tap Download Qwen3 0.6B (614 MB, use Wi-Fi). After that it works offline.
• Type an idea if you want, then hit Write this scene or Suggest 3 choices. The suggested choices still need you to pick where they lead.
• The first use after opening the app takes a few seconds while the model loads.
• It's a tiny model, so think rough drafts, not polished prose. If your phone can handle more, grab a bigger .litertlm model from LiteRT Community (Gemma3-1B-IT is a good one).
Player mode

• Tap Player mode and every button goes away. Only the story is left.
• Pick the story you want to play before switching, since the story picker is hidden too.
• At an ending, tap The end to play again.
• To get back to editing, press and hold the story title for about two seconds.
• The app remembers which mode you were in.

Saving and sharing

• Stories save on the phone automatically.
• Save & share → Save backup file exports a story as a .json file. Do this now and then, because uninstalling the app erases everything.
• Import takes a .json file or pasted story code, so you can trade stories with friends.

Notes and limits

• The app always runs fullscreen. Swipe from the edge to see the status bar for a moment.
• The writing helper uses the CPU, so on older or low-RAM phones it can be slow. Close other apps if it struggles.
• The sample story, Last Train to Dawn, uses its own setting. This project isn't affiliated with Choice of Games, Paradox or World of Darkness.

Credits

The on-device AI runs on LiteRT-LM by Google (Apache 2.0). The default writing helper is Qwen3 0.6B by the Qwen team (Apache 2.0), converted by the LiteRT Community.

