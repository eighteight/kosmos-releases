# Kosmos for testers

Kosmos is an editor and media server for live shows. This page explains how to install it, start it, keep it up to date and report problems.

**Kosmos is in alpha testing.** During alpha, shows aren't migrated to new releases: a show created with an older release isn't guaranteed to open after you update to a new one.

## What you need

- A Mac with Apple silicon (M1 or later) or an Intel processor, running macOS 12 Monterey or later. Each processor has its own download.
- Or a PC with 64-bit (x64) Windows 10 or later. Kosmos for Windows is a preview: it is published as its own pre-release and can be a version behind the Mac build. Generating show apps still needs a Mac.
- A tester licence. Each licence works on one computer; how to get yours is below.

## Install on a Mac

1. Open the [latest release](https://github.com/eighteight/kosmos-releases/releases/latest) and download from its Assets `Kosmos-VERSION.dmg` for a Mac with Apple silicon, or `Kosmos-VERSION-x86_64.dmg` for an Intel Mac. To see which you have, choose Apple menu ▸ About This Mac: it lists a Chip (Apple silicon) or a Processor (Intel).
2. Double-click the dmg. A window opens with Kosmos and an Applications folder.
3. Drag **Kosmos** onto **Applications**, then eject the Kosmos disk (the ⏏ next to it in Finder's sidebar). Start Kosmos from Applications, not from the disk.
4. Open Kosmos. Apple has checked and notarised the build, so macOS asks once whether to open an app downloaded from the internet. Choose Open.

If macOS says Kosmos is damaged or cannot be checked, do not override it in System Settings. Delete the download, download it again from the release page, and tell the developer if the message comes back.

To check a download by hand, compare its checksum with the `.sha256` file next to it on the release page:

```bash
shasum -a 256 ~/Downloads/Kosmos-*.dmg
```

## Install on Windows

1. Open the [releases page](https://github.com/eighteight/kosmos-releases/releases?q=windows&expanded=true) and find the newest release named **Kosmos VERSION for Windows (pre-release)**. From its Assets, download `Kosmos-VERSION-windows-x64-setup.exe`. The latest release link above is the Mac build.
2. Run the installer. It installs Kosmos for your account only, so it needs no administrator rights. You can also add a desktop icon.
3. The installer is not code-signed yet, so Windows SmartScreen may say it protected your PC from an unknown publisher. Choose **More info**, then **Run anyway**. Do this only for an installer you downloaded from the release page.
4. Start Kosmos from the Start menu.

To check the installer by hand, compare its checksum with the `.sha256` file next to it on the release page. In PowerShell:

```powershell
Get-FileHash $HOME\Downloads\Kosmos-*-windows-x64-setup.exe -Algorithm SHA256
```

## Get a licence

The first time Kosmos starts, it shows a licence window instead of the editor.

To try Kosmos before you have a licence, click **Start 30-Day Trial**. The trial has every feature and lasts 30 days from today, today included, or 60 launches of Kosmos, whichever comes first. Reloading a window does not count as a launch. Each computer gets one trial, which cannot be restarted. Kosmos shows the days and launches left each time it starts. While on trial and online, Kosmos asks an online clock for today's date, so changing your computer's clock does not extend it. When the trial ends, the licence window comes back. A show that is running is never stopped. Show apps made with Kosmos open on this Mac during the trial; on another Mac they need a licence.

To get a licence:

1. Click **Copy Machine ID** and send the ID to the developer.
2. You will get back a file named like `licence.yaml`. Save it anywhere.
3. Start Kosmos, click **Open Licence File…** and choose that file. Kosmos keeps its own copy, so you can delete yours afterwards.

To see your licence later, or to replace it with a new one, choose **Help ▸ Kosmos Licence…**. Licences are tied to one Mac. If you move to a new Mac, send its machine ID and ask for a new licence.

## First steps

Kosmos reopens the last show you worked on, with **Show Graph** in front and **Media Navigator** on the right. On a new installation, or if the previous show cannot be restored, it opens **Rocket Science**. Open **Operator Designer** from the top bar when needed. The demo has four beats: **Movie**, **Audio**, **GLSL** (a flight into a fractal in space colours) and **Camera**. The first time it opens, Kosmos makes the demo's movie and sound on your computer, which takes a few seconds. Press **Run**, then **Space** for the next beat. In the Camera beat, choose your camera in the Image Input node's **Source**.

Example shows are under **File ▸ Open Example…**. Together they demonstrate every standard operator with connected, runnable graphs. Open a Beat to read its setup notes.

| Show | What to try | Advance |
| --- | --- | --- |
| Rocket Science | Black-hole movie, sound, GPU space-fractal shader and camera | Space |
| After Reich | Tables, text and OSC chords for phones running Augmented Theatre | Space |
| Media Handovers | Picture, movie, Audio Player, Audio Output and Waveform | Space starts the movie; movie end starts the sound; audio end returns to the picture. Space also advances manually. |
| Time Laboratory | Granular, Motion Blur, Feedback, Levels, Curves, Slow Motion and Hue/Saturation on moving GPU shapes | Space |
| Numbers and Tables | Value Curve, Value, Comparator, Number to Text, Table and Text | Space |
| OSC Loopback | Send an animated value to OSC In inside the same Beat, over localhost, and display the received number | Single Beat; Space sends an extra packet |
| Lines and Lasers | Contours, Vectorizer and Laser Output, with GPU preview when no controller is connected | Space |
| Open Sea | Ocean with a Value Curve on the wind, a sunset the camera travels into, sound lifting the swell, and a Location and a Date that take San Francisco from sunset to stars. The first Ocean takes a few seconds to prepare, and the Beat before it stays on screen; on Windows the show itself starts up to 10 seconds later the first time | Space |
| Above the Clouds | Clouds with a Value Curve gathering a storm, a flight above the clouds into a sunset, and sound stirring a storm. The first Clouds takes a few seconds to prepare, as an Ocean does | Space |
| Bouncing Ball | An operator written in JavaScript that makes a ball fall and bounce, drawn by the built-in Shader. In the second Beat, right-click a Bouncing Ball card and choose **Edit in Operator Designer…**; one change to its code changes both balls | Space |
| Game of Life | One built-in Shader that reads its own previous picture to play Conway's Game of Life. Move **rate** and **sparks** while it plays | Single Beat |
| Smoke and Clouds | Shaders that draw in several passes and fill 3D textures: a ring that leaves a trail of smoke, then clouds read from two blocks of 3D noise. Move **fade** and **drift** in the first Beat, **coverage** and **wind** in the second. To see each pass, right-click the card and choose **Edit in Operator Designer…** | Space |
| Drop the Ball | Beat Output hands the ball's position to the next Beat and Beat Input receives it, so the ball falls where you pressed Space and a ring marks the spot. Remove the cable from **Beat Input.position** to the Shader's **position** in the second Beat to see what is lost without it | Space |
| Live Captions | Microphone into Waveform and Speech to Text, layered with captions | Single Beat; choose a microphone and complete the speech model download |
| Generative Stage | Words typed into Prompt Shaper into Stream Diffusion; camera transformation in the second Beat | Space; complete model setup and choose a camera for the second Beat |

Every multi-Beat example has an event wired to **Beat Output.ready** and a **Next when Ready** connection to the next Beat, including the final return. The new media example reuses the demo's generated movie and sound; its Picture uses the bundled Kosmos image. The OSC loopback needs no external sender or receiver. Laser emission keeps its normal confirmation, and generative examples use the normal model setup and licence prompts.

An example has no file until you save it, and Kosmos asks about saving it only after you edit it. Choosing an example that is already open returns to that copy. After closing it, choosing the example again opens a fresh copy as shipped; open your saved version by double-clicking its file, or with **File ▸ Open…** or **Open Recent**. **Save** writes to its chosen file; **Save As** chooses a separate file.

Edit shared table data by expanding **Edit table** inside a Table operator in **Beat Graph**. There is no separate Tables view. Other operators move aside as an editor expands and readjust when it closes. **View ▸ Media Navigator** shows or hides the media sidebar.

An operator you write belongs to the show you wrote it in. To use it in every show, right-click its card in **Beat Graph** and choose **Add to My Kosmos**. It then appears in the toolbox of each show you open in its own **My Kosmos** group, with a rocket as its icon unless you picked another in Operator Designer, and leaves **This Show**. The same goes for every other show that has the same operator. Operators that belong to the open show only are in the **This Show** group. Both groups come before the built-in operators. Undo takes an operator you have just added out of My Kosmos again, and Redo adds it back. A show always carries its own copy, so it plays on a computer that does not have your library. After you improve an operator, its card offers **Update My Kosmos**; other shows that use it offer **Update This Show**, and none changes until you ask.

- **Movies:** HAP is the best choice for clips you scrub or trim. On a Mac, ProRes plays through macOS's own decoder; Kosmos for Windows does not play ProRes, so convert such clips to HAP. H.264 plays, but scrubbing it is slow.
- **Cameras:** on a Mac, the first time an Image Input uses a camera, macOS asks whether *Kosmos Hardware* may use it. If you said no, allow it in System Settings ▸ Privacy & Security ▸ Camera, then choose **Check Camera Access** on the node. On Windows, if no camera appears, check that Settings ▸ Privacy & security ▸ Camera lets desktop apps use the camera.
- **NDI®:** works on Mac and Windows without installing anything, because Kosmos includes the NDI runtime. To use a different NDI runtime, point **Locate Backend** on the Image Input node at its `libndi.dylib` (Mac) or `Processing.NDI.Lib.x64.dll` (Windows). More about NDI, and NDI's free tools, at [ndi.video](https://ndi.video/).
- **Syphon (Mac):** works without installing anything, because Kosmos includes the Syphon framework; it receives from any app that publishes a Syphon server. To use a different Syphon.framework, point **Locate Backend** at it.
- **Spout (Windows):** works without installing anything, because Kosmos includes the Spout2 SDK; choose **Spout** as the Image Input node's **Provider** and it receives from any app that sends a Spout sender. Spout shares GPU textures only between applications on the same graphics processor: on a laptop with two GPUs, set the other Spout application to the same GPU as Kosmos in Windows Settings ▸ System ▸ Display ▸ Graphics (Kosmos follows its own **Graphics processor** preference). Stream Diffusion's own Spout publisher is aligned with Kosmos automatically.

Kosmos includes its own C++ to WebAssembly compiler. On Windows and on macOS 14 or later, a C++ operator built for WebAssembly needs no separate compiler or CMake: **Build & Check** compiles it inside Kosmos. Choosing the native C++ target still needs a C++17 compiler and CMake.

Apple silicon Macs running macOS 12 or 13 still run Kosmos and every built-in operator, but the bundled compiler needs macOS 14. To write your own C++ operator on those Macs, install Apple's developer tools and CMake and use a native C++ operator; otherwise point **Kosmos: Wasm Toolchain** at a compatible clang++ and wasm-ld. To install Apple's tools and CMake, open Terminal and run:

```bash
xcode-select --install
brew install cmake
```

Python operators need Python 3; Apple's developer tools install it on macOS, while on Windows install Python 3. JavaScript operators need nothing extra. **Generate Show App** is available on a Mac only, and a show containing native C++ operators needs their compiler and CMake to generate it.

## Terms of use

Kosmos is pre-release software lent to you for testing. By installing it you agree to these terms.

- Kosmos includes the NDI® runtime by Vizrt NDI AB, under the NDI SDK licence. Its copyright and licence notices are in **Help ▸ About Kosmos… ▸ Third-Party Notices**.
- Kosmos includes Syphon.framework, copyright 2010 bangnoise (Tom Butterworth) & vade (Anton Marini), under its BSD licence, whose full text, with its disclaimer, is in the same place.
- Kosmos for Windows includes the Spout2 SDK (SpoutGL), copyright Lynn Jarvis, under its BSD 2-clause licence, whose full text, with its disclaimer, is in the same place.
- You may not modify, reverse engineer, disassemble or recompile the NDI software in Kosmos, or the protocols it uses over a network or on the computer, and you may not try to. You may not get around its technical limitations, or remove, hide or change its proprietary notices and labels.
- Kosmos, and the NDI software in it, are provided "as is", without any warranty from the developer, from Vizrt NDI AB or from their licensors. As far as the law allows, none of them is liable for any damage, direct, indirect, incidental or consequential, that comes from using Kosmos.
- You will comply with the export laws and regulations of the United States and will not export Kosmos, or any part of it, in breach of them.
- If you write software that uses NDI through Kosmos, it must comply with the NDI SDK licence, work fully with current NDI, and pass these terms on in its own licence agreement.

## Updates

Kosmos checks for a new version shortly after startup and every 10 minutes while it is open, on Mac and Windows alike. A small download icon appears in the bottom status bar beside the performance indicators when an update is available. Hover over it to see the version; click it to download the update. If the connection drops or you change networks while it downloads, Kosmos keeps the bytes it already received, reconnects by itself where it stopped and shows **Reconnecting** in the footer; Cancel also stops it while it waits. If the download has to stop, click the update icon again to continue from where it stopped. Kosmos checks that it is the genuine, notarised release, then asks you to restart. It prompts to save unsaved work before quitting, replaces itself and opens again. To check immediately, choose **Help ▸ Check for Updates…**; an available update appears through the same icon.

If you installed the Intel version on a Mac with Apple silicon, Kosmos 0.1.149 and later offer the Apple silicon version as an update, which runs faster on that Mac.

An update started from Kosmos 0.1.0 or 0.1.1 installs the new version but does not open it. When Kosmos has closed, open it yourself from Applications. From 0.1.2 on, Kosmos opens again by itself.

Kosmos can only replace itself when it is in a folder you can change, such as Applications, and not when it was opened from the dmg; if it cannot, it says what to do. To stop the automatic checks, choose **Kosmos Settings** (on macOS, **Settings…** in the Kosmos menu or ⌘,), turn off **Check for updates every 10 minutes** and choose **Save**.

You can also update by hand from the [release page](https://github.com/eighteight/kosmos-releases/releases), where each build is listed with what changed:

1. Quit Kosmos.
2. Download the new dmg and open it.
3. Drag **Kosmos** onto **Applications** and choose Replace.

Your settings, licence and show files are kept either way, because they live outside the app. During alpha, though, a show made with an older release isn't guaranteed to open in the new one. If an update goes wrong, `~/Library/Logs/Kosmos/update.log` says why; please include it in your report.

On Windows, Kosmos looks for the newest Windows build, which can be a version behind the Mac build. It checks the installer's size and SHA-256 checksum against the release, asks you to restart, prompts to save unsaved work, runs the installer after quitting and opens again. To update by hand, quit Kosmos and run the newer installer from the [releases page](https://github.com/eighteight/kosmos-releases/releases?q=windows&expanded=true); it replaces the installed Kosmos. If an update goes wrong, `%LOCALAPPDATA%\Kosmos\update.log` says why.

## Reporting a problem

In Kosmos, choose **Help ▸ Report a Bug or Suggest a Feature…**. It opens the [forms on GitHub](https://github.com/eighteight/kosmos-releases/issues/new/choose) in your browser. For a slow show, use **Report to the Developer…** in **Help ▸ Diagnostics…** instead, which fills in the details for you.

Please include:

- the Kosmos version, which is in the release's name and in the dmg's or installer's name;
- your Mac model and macOS version, from  ▸ About This Mac, or your Windows edition and version, from Settings ▸ System ▸ About;
- what you did, what you expected and what happened instead;
- a screenshot, and the show file if you can share it;
- the logs, if possible: in Kosmos, open the command palette (⇧⌘P on a Mac, Ctrl+Shift+P on Windows), run **Developer: Open Logs Folder**, and zip the newest folder.

## Where Kosmos keeps its files

On a Mac:

| What | Where |
|---|---|
| Settings, window state, logs | `~/Library/Application Support/Kosmos` |
| Licence, trial record | `~/Library/Application Support/io.eight.eightpp` |
| Second copy of the trial record | `~/Library/Preferences/io.eight.eightpp.trial.yaml` |
| Editor extensions | `~/.kosmos-ide` |
| Your own operators (My Kosmos) | `~/Documents/My Kosmos` |

To remove Kosmos completely, quit it, move Kosmos.app to the Trash, and remove these items. Keep the My Kosmos folder if you want to keep the operators you wrote.

On Windows:

| What | Where |
|---|---|
| Settings, window state, logs | `%APPDATA%\Kosmos` |
| Licence, trial record | `%APPDATA%\io.eight.eightpp` |
| Second copy of the trial record, update log | `%LOCALAPPDATA%\io.eight.eightpp`, `%LOCALAPPDATA%\Kosmos` |
| Editor extensions | `%USERPROFILE%\.kosmos-ide` |
| Your own operators (My Kosmos) | `Documents\My Kosmos` in your user folder |

To remove Kosmos completely, quit it, uninstall it from Settings ▸ Apps ▸ Installed apps, and remove these folders. Keep the My Kosmos folder if you want to keep the operators you wrote.

---

NDI® is a registered trademark of Vizrt NDI AB.

<!-- kosmos-performance:start -->
## Release performance

[Performance reports and running history](performance/README.md), including per-operator FPS, CPU, memory and the changes worth noticing in each release.
<!-- kosmos-performance:end -->
