<p align="center"><img src="https://flying-finish-rallysport.github.io/img/og.jpg" alt="Flying Finish" width="720"></p>

# Flying Finish: a career mode for Richard Burns Rally

**A full rally career for Richard Burns Rally. Free.**

From club rallies to the Global Rally Championship, with a crew, a service park, rivals and a story.

**Website: https://flying-finish-rallysport.github.io**

## Download

> **1.0.1: three fixes from player reports.** RallySimFans stages that crashed while loading now load (the RSF Launcher stages built on another stage), RBR no longer opens in a window on 1440p and other large screens (Flying Finish reads the RSF Launcher's own screen setting), and careers carried over from an earlier version no longer show rounds with no stages. Everything in 1.0 is still here: car physics linked on a fresh RSF install, RBR full screen in front of the game, the RBRControls crash fixed, skippable tutorials and UI SIZE.

Get every file from the **[latest release](https://github.com/Flying-Finish-Rallysport/flying-finish/releases/latest)**:

- `FlyingFinish-Setup-1.0.1.exe`
- `FlyingFinish-Setup-1.0.1-1.bin`
- `FlyingFinish-Setup-1.0.1-2.bin`
- `FlyingFinish-Setup-1.0.1-3.bin`

All of them are needed. Put them in the same folder.

## Requirements

> **Requires Richard Burns Rally with RallySimFans (RSF) installed.** Flying Finish builds its own copy of the game from your RSF install. Your RSF install itself is never changed. RSF is free at [rallysimfans.hu](https://www.rallysimfans.hu).

- Windows 10 or 11, 64-bit
- Free disk space: the size of your RBR folder plus about 4 GB
- A wheel or a controller. Keyboard works too.

## Install

1. Download **all four files** into the same folder.
2. Run `FlyingFinish-Setup-1.0.1.exe`. It finds the .bin files by itself. If one is missing it asks for "disk 2": download that file into the same folder and click OK.
3. Flying Finish isn't code-signed, so Windows says **"Windows protected your PC"**. Click **More info**, then **Run anyway**.
   To check the files first, open PowerShell in that folder and run
   `Get-FileHash .\FlyingFinish-Setup-1.0.1* -Algorithm SHA256`
   and compare with the checksums in the release notes.
4. Point setup at your RSF Richard Burns Rally folder, and choose where Flying Finish goes (not under Program Files).
5. Setup copies the game into its own folder. On a big install that takes a while. Then Flying Finish opens. Your first career starts at a festival. Go and meet people.

## What it is

Flying Finish is a separate Windows app that runs alongside Richard Burns Rally. It plans your seasons and hands each stage to RBR to drive. Every time you drive comes back into your career.

- **A licence ladder** from club rallies and rallysprints to the National, the Continental and the Global Rally Championship, across five car classes and 48 cars.
- **Real rally structure:** shakedown, loops, short and long services, road sections, time controls, road order, penalties, power stages.
- **Your crew:** a mechanic, a co-driver who reads the notes his own way, and a mate who films everything. Damage you leave can come back.
- **Money that matters:** entry fees, tyres, repairs, backers who pay by results, prize money, offers from teams.
- **Rivals with their own stories**, their own music, and opinions about you on the phone.
- **Rally University:** in-game lectures that explain every system.
- **Your own dash in the car:** dials or a full dash, trip meter, shift lights, gear indicator and warning lights, placed where you want them.
- **A Player's Manual** comes with the game. Open it from Rally University.

## Uninstall

Windows Settings → Apps → Flying Finish. Setup then asks, separately, about Flying Finish's game folder and about your careers. Both are kept unless you say yes. Your RSF install is never touched.

## What's not in the download

No part of Richard Burns Rally itself, and no other author's plugin. NGP, the PaceNote plugin, NGPCarMenu and the rest come from your own RSF install. The cars, stages, co-driver packs and plugins belong to their authors, and every one of them is named in the credits (in the app, and `CREDITS.txt` in the install folder).

**If you made something Flying Finish uses and want it removed, tell us and it comes out. No questions asked.**

## Feedback

- **In the game:** press **F1** on any screen, pick what it's about and type your note. No account needed.
- **Here:** open an [issue](https://github.com/Flying-Finish-Rallysport/flying-finish/issues), or email **flyingfinishrally@gmail.com**.

## Support

Flying Finish is free and always will be. If you want to buy the crew a coffee: https://ko-fi.com/flyingfinish

## Thanks

- The **RallySimFans team** for the free RBR mod, and for curating car and stage releases (www.rallysimfans.hu).
- **WorkerBee** for NGP and the pace-note system, and **every car, stage and co-driver author** whose work this career drives on.
- Character voices made with **ElevenLabs** (elevenlabs.io).
- The RBR community.

The Flying Finish team
