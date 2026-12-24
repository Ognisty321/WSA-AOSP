<!--
How to keep this file:
- Every change users notice goes under "Unreleased" as it lands, in plain words: what changed
  for them, with the number that shows it when there is one.
- At a release, the section of the build (else "Unreleased") is the "What's new" of its GitHub
  release; the first release has none. Once it is out, rename "Unreleased" to
  `[BUILD] - YYYY-MM-DD`, add an empty "Unreleased" above it and a link line at the bottom.
- Headings: Added, Changed, Improved, Fixed, Security. Leave out the empty ones.
-->

# Changelog

What changed from one build to the next. The build number is the date and time of the Android
build (`YYYYMMDD.HHMM`); a `-rN` suffix marks the same Android image with new Windows host files.

## [Unreleased]

## [20261223.2358] - 2026-12-24

### Changed

- Android 17 QPR2, Google's second quarterly release of Android 17 (`android17-qpr2-release`,
  SDK 37.2), instead of the first Android 17 release. The security patch level is 5 December 2026.
  One line of the fix for CVE-2026-59054 that is missing in Google's branch is added.
- The kernel is Linux 6.18.70 instead of 6.18.67, without root and with every kind of root.
- The root variants come with the newest versions: KernelSU 32777 (manager v3.3.2) and
  KernelSU-Next 33768 (manager v3.4.2-413), and SuSFS v2.4.0 of 18 December in them and in
  SukiSU-Nova. SukiSU-Nova v3.0.0, Magisk v31.1, Kitsune Mask and Magisk Alpha have no newer
  release.

### Improved

- The first start, and the first one after an update, is faster: Android no longer unpacks its
  modules to the disk then. On the same PC, with its processor equally busy both times, the first
  start took 80 to more than 120 seconds before the change and takes 46 to 54 seconds now.
  Android's data are 467 MB smaller, the download is 190 MB larger.
- When Windows shares no folder with Android, the Android log now says so and what to turn on. It
  had two errors, "Mount virtiofs failed ... Invalid argument", which looked like a fault. The
  README has a new section about sharing Windows folders.

### Fixed

- Android on a slow PC is no longer turned off before it has finished starting. WSA gives it two
  minutes, then turns it off and begins again, which on a slow processor or a hard disk never
  ends. WSA Tray now gives a slow start up to 15 minutes. Another port had reports of
  this, one from a PC with a Core i5 of 2012. Without WSA Tray, see "Android never finishes
  starting" in the README.
- WSA no longer closes a second after its start on PCs where Windows refuses to run Microsoft's
  crash report helper in efficiency mode (`WsaClient.exe`, 0xc0000409 in `ucrtbase.dll`). Another
  port reported this and found the reason.
- HEVC videos no longer fail when you skip to another place in them. Players showed an error or
  started the video again at almost every skip. After a skip, AV1 videos had wrong times and MPEG-2
  videos one picture from before it.
- A video can move to another part of an app while it plays, for example to full screen, without
  starting again. Android 17 refused that for every hardware decoder of WSA, and the app got an
  error.
- Closing an MPEG-2 video could stop all video in Android until WSA was restarted, about once in 500
  times. The Windows decoder waited for itself.
- A video that changes its size while it plays, as streams do when they adapt to the connection, no
  longer stops for good at the change. It happened when the processor was busy: 5 of 15 tries in a
  test with a loaded processor. The fault is in Microsoft's video decoders for Android, which have
  been like this since the first WSA.
- Screen sharing: the question whether an app may record the screen now appears in the app's
  window. The window only went dark, so Gemini, screen recorders and video calls could not start
  a capture.
- ARM apps that keep their native libraries inside the APK (`extractNativeLibs="false"`) find them
  again when they look for them on their own, as many React Native apps do. Another port reported
  this for Memrise.
- An ARM app no longer closes when it replaces the handler of a signal that a library outside its
  ARM code had set up in its own way. Another port reported this for Blockman GO.

## [20261211.0109] - 2026-12-11

### Fixed

- Apps that set up their threads by the number of processors no longer fail on PCs with 16 or
  more logical processors. Apps now see at most 8, as on a phone, and still run on all of them;
  games and other native code see the real number. Hago closed at its start on such PCs.
- An app that asks the graphics driver whether the graphics device was reset
  (`glGetGraphicsResetStatus`) now gets the answer "no". The first answer was a random number,
  which an app can take for a lost device and build its renderer again. Another port reported
  this as Firefox flashing on its first page; Firefox 162 on this port did not show it.
- ARM64 apps whose protection library calls a function of Android's native bridge library by
  its address no longer close at that call. Another port reported this for WePlay; WePlay 6.6.4
  started on this port before the fix as well.

## [20261209.1908] - 2026-12-09

### Changed

- The kernel is Linux 6.18.67 instead of 6.18.66, without root and with every kind of root. It is
  the newest release of Android's kernel for Android 17 (`android17-6.18-lts`, 7 December), with
  759 bug and security fixes since the last one, among them use-after-free fixes in FUSE and
  virtiofs, which carry the Windows folders and the media storage of Android.

### Fixed

- Root with SuSFS (SukiSU-Nova, KernelSU and KernelSU-Next with SuSFS): the kernel no longer keeps
  a piece of its memory for every program that a shell, a module or a service starts. After 7
  hours of use about 5,700 of them were left over, and scripts that run commands all the time
  made the number grow without end. SuSFS fixed the same mistake for KernelSU on 8 December; this
  build has the fix in all three.
- Games that cannot change their size (most Unity games: Bloons TD 6, Hill Climb Racing 3, Pixel
  Gun 3D) fill a maximized window and full screen (F11), keeping their aspect ratio. They stayed
  at the size they started with in the middle of black bars, e.g. 1280×720 in a 3424×1361 window.
- Mouse, touch and pen input comes from the touch screen device instead of "no device", so apps
  that ignore input without a device take the clicks: WhatsApp Business ignored them while
  registering.
- ARM64 apps that call the functions of their window directly no longer crash. Video players that
  manage the buffers of their window do that: Douyin 41.2 caught such a crash in the background,
  and users of Douyin 41.4 saw its video stop on the first frame.
- ARM64 apps see one linker in their memory map, the ARM64 one, under the path it has on a phone.
  Security SDKs that read it (`libmsaoaidsec.so`, in HoYoLAB CN and Qidian) crashed at start when
  the map and the file disagreed.
- Apps with only ARM code that declare `multiArch` and target Android 15 or newer install again;
  Android rejected them.
- Apps that use OpenGL ES without ANGLE (Cocos Creator 3 games, Rocket League Sideswipe) get ASTC
  textures; they had only ETC and showed missing textures or refused to start.
- Fences and semaphores of a Vulkan app minimized for more than 5 seconds are no longer lost, and
  a fence that timed out is no longer reused while the GPU can still signal it, which could close
  WsaClient. A Vulkan window takes about 19 MiB less memory per image at 3440×1440.
- An ANGLE crash with an empty command buffer when an image changes layout (fix from ANGLE).

## [20261207.1631] - 2026-12-07

### Added

- TalkBack, the screen reader of WSA 2407 (Ctrl+Win+T, or start Narrator): it was missing from the
  image. It reads with the voices of Windows.
- With Google apps: backup to the Google account can be turned on in Settings (off by default).
  Apps found no backup service before.
- With Google apps: Google's password and passkey services are the default ones, also after an
  update if nothing else was chosen.

### Changed

- The kernel is Linux 6.18.66 instead of 6.18.65, without root and with every kind of root. It is
  the newest release of Android's kernel for Android 17 (`android17-6.18-lts`, 2 December), with
  1,045 bug and security fixes since the last one.
- The root variants come with the newest versions: KernelSU 32751 (manager v3.3.1-71) and
  KernelSU-Next 33760 (manager v3.4.2-405). SuSFS v2.4.0 in them and in SukiSU-Nova is at its
  state of 4 December: hidden paths are hidden from every isolated process, and SELinux hiding
  no longer takes a legitimate type for a hidden one. SukiSU-Nova v3.0.0, Magisk v31.1, Kitsune
  Mask and Magisk Alpha have no newer release.

### Fixed

- Browsers for ARM64 based on recent Chromium draw pages: Microsoft Edge opened, but every page
  stayed blank. The processes of an app zygote of an ARM64 app all died, and the failing start of
  one held up the start of every other app for up to a minute. Their own seccomp sandbox, whose
  rules are written for an ARM64 kernel, no longer ends ARM64 processes either.
- ARM64 apps that compile code as they run (browsers such as Firefox) no longer crash when they free
  or change that code at the wrong moment. There were two causes, one in this project
  and one in Google's translator.
- The first sandboxed process of an app with an app zygote (tabs of browsers) is no longer killed at
  times when another process of the app starts at the same moment, a bug of Android 17 itself.
- Windows Subsystem for Android could hang for good at the first start, or after a change of the
  Windows language, on PCs with few processor threads: no app started and it could not be turned
  off (with 2 threads 2 hangs out of 2 starts, now none).
- Regular expressions of native code match characters outside ASCII (Polish, Japanese and others),
  as on phones.
- With Google apps: the certificate for updates of the emoji fonts, without which all were
  rejected, is in the image, and Google Play services may detect the activity.
- With Google apps: apps that ask Google Play services for the location get one. Play services had
  no location permission, so they never gave any (they now have the permissions they have on
  phones).
- The Files app opens the internal storage with the Windows folders, as in WSA 2407, instead of
  Downloads.
- ARM64 apps that ask Android for the Java environment of a thread without a place to put it
  (Alipay and others) get an error back instead of crashing.
- ARM64 apps and games built with Mono no longer abort at the first signal they handle: their
  signal handlers get the floating point registers, as on phones.
- ARM64 apps that look into Android's linker by its file (ByteHook, used by Blue Archive and
  other ByteDance SDKs) find the ARM64 linker instead of the x86_64 one.
- 32-bit ARM apps see an ARM processor in `/proc/cpuinfo` again, so Unity games that check it start.
  Android 17 had dropped what showed it to them.
- Without Google apps no app is offered a geocoder (addresses from coordinates) that cannot answer:
  the one of WSA 2407 fails every request, as its Microsoft service no longer answers. Apps now
  use their own way, as on Android without Google. With Google apps the geocoder of Google Play
  services works as before.
- The window of keyboard and mouse as a pad looks right on large and ultrawide monitors: the pad
  stops growing once it is large enough (on 3440 x 1440 it was 1500 pixels wide, now 800), and the
  keys stand next to it instead of at the edges of the window. The lines from the keys to the
  buttons are visible on the white pad in the dark theme and on the dark pads in the light theme.

### Security

- Android security fixes of December 2026 (security patch level 2026-12-01): the 22 changes
  Google published for Android 17 on 1 December, in the system server (rollbacks, windows,
  shared libraries, face unlock), media decoders and extractors, input, Wi-Fi Aware, cell
  broadcasts, the media provider, APEX and DSU. The two NFC fixes do not concern WSA, which has
  no NFC.

## [20261129.1648] - 2026-11-29

### Added

- Google WebView (also Beta, Dev and Canary) can be chosen as the WebView implementation, in both
  the GApps and the NoGApps package
  ([issue 3](https://github.com/Ognisty321/WSA-AOSP/issues/3)). Install it, from the Play Store or
  with `adb install`, and pick it in Android's developer options under "WebView implementation".
  It needs Google's release signature, a version that is not older than the WebView of the image
  (145) and one APK with both x86_64 and x86 libraries, which is what the Play Store delivers. The
  WebView of the image stays the default and comes back when the chosen one is disabled or
  uninstalled.

### Changed

- The kernel is Linux 6.18.65 instead of 6.18.33, without root and with every kind of root. It is
  the newest stable release that Android's kernel for Android 17 has (`android17-6.18-lts`), 32
  stable updates with their bug and security fixes further than before.

### Fixed

- After long or heavy use, 32-bit apps no longer stop starting and installing apps no longer hangs:
  once Android had used up 65,535 process and thread numbers since it started, every new 32-bit
  process hung. That also stopped web pages inside apps, whose WebView renderer is 32-bit. The
  numbers now start over at 32,768, as on a phone. Until you update, restarting WSA helps.

## [20261124.2016] - 2026-11-24

### Changed

- KernelSU-Next comes at its newest version, 33646, with SuSFS v2.4.0. Its manager is
  v3.4.2-291, which upstream's CI built for this driver: the manager of the v3.4.2 release does
  not speak the driver's newer interface. SukiSU-Nova, KernelSU, Magisk, Kitsune Mask and
  Magisk Alpha have no newer version.

### Fixed

- Unity games with Optimized Frame Pacing (Swappy) keep their frame rate on fast monitors
  (144 Hz and up). Such a game, for example Guardian Tales on a 280 Hz monitor, ran at 54 fps
  after its start and slowed down by itself to 5 fps within about two minutes, for good, until
  it was started again. Android gave the game the timing of the monitor's refresh next to the
  slower rate games get (56 fps on 280 Hz, 48 fps on 144 Hz), and the frame pacing library
  worked out a wrong delay from it.
- The WSA Tray icon shows "partially running" again after WSA turns itself off when no app is
  open. It could stay at "turning off" for good, with Start greyed out, until the tray was
  started again: WSA brings up its stand-by machine as the old one goes, and the tray, which
  looks once a second, did not see the moment without one.
- Apps that draw their window in software (without hardware acceleration) show it right. Such
  a window was green, its content three times side by side and striped (GameGuardian, for
  example): the host took three of every four bytes of each pixel. Screenshots and other CPU
  reads of what such a window or a game draws into it are right too.
- Web links that a Windows program opens go to an Android app only when Android would give
  them to it: the website names the app (verified App Links) or you picked the app for it, and
  "Open supported links" is on for the app in the Android settings. Before, Windows sent to WSA
  the links of every host an app merely listed: hosts nobody verified, names that are no web
  address at all (Bloons TD 6 listed "map" and "game"), Google sign-in and Play links
  (accounts.google.com, play.google.com), and the links of apps whose links you switched off.
  Such a link started WSA only to end in the browser. A change in Android (an app's links
  verified after it is installed, switched off or on, a host picked) reaches Windows in about
  2 seconds.
- Apps with more than one launcher activity get their own name and icon in the Start menu.
  Such an app (GameGuardian, for example) was called "Complete action using" ("Wykonaj
  działanie" in Polish) with the icon of Android's app chooser; it now has the name and icon of
  the activity WSA starts.
- After a system update every app is reported to Windows once more, so the fixes above and the
  `file:` and `content:` fix of 20261121.1938 reach apps installed before the update too, not
  only at their next update.

## [20261121.1938] - 2026-11-21

### Added

- "Android volume" in the menu of the WSA icon in the notification area: a flyout like the
  volume flyout of Windows, with a slider, a mute button and the level, for the volume inside
  Android. It follows what apps and the Android settings do to the volume as it happens, and
  works with the mouse wheel and the keyboard (arrows, M to mute) and with screen readers. It
  needs no developer mode. BlueStacks, MuMu and Google Play Games have such a control in their
  window; in WSA the only slider was in the Android settings.

### Changed

- The volume of Android is a real one, as on a phone: apps can change it and see it change
  (the volume swipe of video players, volume sliders in apps). It has 100 steps, as the volume
  of Windows has (a phone has 15). It starts at the maximum, so WSA is as loud as before, and
  it stays where an app leaves it; "Android volume" (above) sets it back. The volume keys of
  the keyboard still set the volume of Windows: Windows does not pass them on to Android, so
  apps that wait for a volume key (videos that unmute at volume up) get one only from
  `adb shell input keyevent 24`.
- The root variants come with the newest versions: SukiSU-Nova v3.0.0 as its release now has it
  (version 35000, which upstream published under the same tag on 17 November; with 30000 the
  manager offered it as an update), KernelSU 32735 (manager v3.3.1-55) and KernelSU-Next 33555
  (manager v3.4.2-200), each with SuSFS v2.4.0. Magisk v31.1, Kitsune Mask and Magisk Alpha
  have no newer release.

### Improved

- Google Play services sets the DeviceConfig flags of Android, as on phones with the Google
  apps (about 1,700 flags of Google's own modules and apps; the flags of the platform code are
  fixed in the build). Before, every attempt was refused and logged with an error, some 1,700
  times in the first 20 minutes after a start.
- Apps that name a window size in their manifest open at that size the first time. Before,
  the size was dropped, as in WSA 2407, and the app got the default window (1280 x 720 for
  landscape apps).

### Fixed

- WSA no longer restarts over and over when Windows is set to a time zone that Windows has
  no IANA name for (for example "British Columbia Standard Time"). Android keeps its last
  time zone then; you can pick the right one in the Android settings.
- The time zones follow tzdata 2026f. British Columbia, Alberta, the Northwest Territories
  and Manitoba no longer change their clocks after 1 November 2026, and Android showed the
  time an hour off there. Morocco and Cuba changed too.
- Ctrl+Backspace deletes the word before the cursor instead of typing an invisible
  character.
- Android apps no longer take over the `file:` and `content:` links of Windows. An app that
  opens any file (a file manager, the root manager) registered itself for them.
- `adb install` no longer hangs after a Google Play Protect dialog (such as "Harmful app
  blocked"). WSA cleared the Play Store from memory as soon as the dialog
  closed, before it could pass on your answer, so the app was neither installed nor refused.
  Now "Install anyway" installs it and "OK" refuses it at once. Microsoft's WSA cleared apps
  the same way.

### Security

- Android security fixes of November 2026 (security patch level 2026-11-01): the 104 changes
  Google published for Android 17 on 2 November, in the system server, media, Bluetooth,
  Wi-Fi, telephony and other parts. The NFC fix of the bulletin does not concern WSA, which
  has no NFC.

## [20261116.1125] - 2026-11-16

### Added

- wsapad (keyboard and mouse in games) speaks all 55 languages of WSA, not only English and
  Polish. It follows the first language of Windows Settings > Time & language that WSA has, the
  way WSA itself does, and uses WSA's own words for its settings. `language = de-DE` in the
  `[general]` part of wsapad.ini picks another one.

### Changed

- The root variants come with the newest versions: SukiSU-Nova v3.0.0, KernelSU 32730 (manager
  v3.3.1-50) and KernelSU-Next 33553 (manager v3.4.2-198), each with the SuSFS v2.4.0 of
  15 November 2026. Magisk v31.1, Kitsune Mask and Magisk Alpha have no newer release.
- SukiSU-Ultra is now called SukiSU-Nova, and v3.0.0 is its release after v4.3.0-r2. Its manager
  is a new app (SukiSU Nova, `com.sukisu.nova`) that installs next to the old one. After the
  update install it from the folder of the root; the old manager (SukiSU) then says "Not
  installed" and can go: `adb uninstall com.sukisu.ultra`. Your modules and the apps you
  allowed root stay.
- The SukiSU Nova manager has a Zygisk of its own (Settings > Built-in Zygisk), so a Zygisk
  module is no longer needed. It works in both SukiSU folders, for 64-bit apps.

### Improved

- Vulkan 1.4 for Android apps instead of 1.3, where the graphics driver of Windows has it. Three
  parts were renewed together: the Windows side of the graphics (gfxstream) follows its upstream
  of November 2026, the package carries the Vulkan loader 1.4.363 of Khronos instead of
  Microsoft's 1.3.261, and Android's Vulkan driver is built from the current Mesa instead of the
  one of March 2026. Of the 35,303 cases of the Vulkan conformance tests the port runs, 29,247
  pass now instead of 23,783 (the others are features the device does not have), and none fails,
  as before.
- A Vulkan call that waits for an answer of Windows returns in 0.8 µs instead of 1.2 µs, and
  every other Vulkan call costs the app about 80 ns less: the driver formatted a name for a
  tracing tool on every call, though no such tool was there.
- Games that draw with OpenGL ES (Genshin Impact among them) stutter less when they show
  something for the first time. Android's Vulkan driver now passes on the pipeline libraries of
  the Windows driver, so a pipeline is put together from parts compiled while the game loaded
  instead of being compiled whole in the middle of a frame. A walk through the world of Genshin
  Impact on a new driver cache had 831 such compiles of 8 ms or more in 12 minutes (30 ms in
  the middle, up to 650 ms), now 10 in about 15 minutes, none longer than 19 ms. A game
  compiles its shaders once more at its first start after the update.
- Games whose frames take the graphics card several milliseconds reach the screen at an even
  pace. Android handed such a frame to the display while the card still drew it, so it showed
  up when the card was done: on time, or a refresh of the monitor late, and the next one then
  early. In the world of Genshin Impact on a 280 Hz monitor 84 % of the frames came exactly
  one frame time (17.9 ms) after the one before and the others 14 or 21 ms after; now 99 % do.
  A frame now waits until it is drawn, which adds about 4.5 ms from the game to the screen in
  such a game and about 1 ms from a click to the screen in a light one.

### Fixed

- An app or game that quits while one of its threads still draws with Vulkan (or with OpenGL ES
  through ANGLE) no longer ends with a crash in Android's log. Its exit destroyed locks of the
  Vulkan driver and of the port's Vulkan layer that the drawing thread then took.
- Task Manager no longer shows WsaClient with a "Dedicated GPU memory" that grows with every
  frame an app draws. The memory was never really used, but the number reached hundreds of GB:
  20 seconds of scrolling Android Settings added 24.7 GB to it, now nothing. Windows still adds
  the size of a window when one opens or is resized, so the number can end up somewhat above
  the real use.
- All Android apps could stand still together for 3 seconds. A request about a finished piece
  of Vulkan work could reach Windows after the app had already put the object it was about to
  new use, and Windows then waited for work that never came, with every other request of
  Android behind it. It was rare, mostly while apps started and stopped. The request now says
  which piece of work it is about.
- Genshin Impact: leaves and branches of bushes close to the camera no longer flash dark blue
  for a frame. The game draws them twice and counts on both passes giving exactly the same
  depth, which the graphics driver of Windows promises only to shaders that ask for it; now
  every shader asks. In a test spot 21 of 563 screenshots had holes in the leaves, now none of
  3,000, and frames take as long as before.
- Android apps could lose Vulkan (and OpenGL ES, which runs on it) until WSA was restarted, and
  WSA then did not turn off, on PCs where another program had put a Vulkan layer of its own
  into Windows: screen recorders, overlays, game trainers. Two apps that started drawing at
  the same moment could lock each other up inside such a layer. WSA no longer loads these
  layers, which it had no use for.
- An app whose shader has a `precise` variable and writes to a named interface block no longer
  crashes while the shader compiles.
- wsapad: "Picture of the game" in the touch controls never got a picture and said "Android gave
  no picture". It takes one now.
- wsapad: "Add game" lists every open app of WSA. A game that already had its controls was left
  out, and with no other app open the menu said "No WSA app windows are open". Such a game now
  stands at the end of the list, marked "Added", and a click shows its controls.

## [20261112.1628] - 2026-11-12

### Added

- A build without Google apps. Every build now comes as `GApps` (Google Play services and the
  Play Store, as before) and `NoGApps` (the same Android without them)
  ([issue 1](https://github.com/Ognisty321/WSA-AOSP/issues/1)).

### Changed

- A build no longer comes as one ZIP per root. Both variants come without a root and with every
  root in their folder `Root`: run `Root\Root.bat` and pick SukiSU-Ultra, KernelSU, KernelSU-Next
  (each with SuSFS), SukiSU-Ultra without SuSFS, Magisk, Kitsune Mask or Magisk Alpha. Your apps
  and data stay, `Root\Root.bat NoRoot` takes the root out again, and an update with
  `Run.bat -KeepData` keeps the root you had. A release is two downloads instead of eight.

### Improved

- wsapad (the keyboard and mouse as a controller, or as touches) costs next to nothing while it
  waits in the background: under 0.1 % of a processor core and about 10 wake-ups a second instead
  of 0.9 % and 740, 10 threads instead of 50, and 4 MB of memory instead of 96 MB. It no longer
  keeps a Direct3D device for a window nobody sees, starts no `adb` while WSA is not running, and
  is told when the game comes to the front instead of looking for it all the time.
- wsapad is between the keyboard and Windows only while a game of WSA with a profile is in front.
  Other windows, Windows games among them, run without it in between. In a game, Win, Alt+Tab,
  Alt+F4, Ctrl+Esc and Win+Shift+S work also when the profile uses Shift, Ctrl, Alt, Tab or Esc.
- The window of wsapad: View, Menu and the Xbox button (−, + and Home on the Switch pad) have
  their labels above the picture, next to the buttons; the keys of a button stay on one line
  where there is room; the line to a button no longer runs across its neighbour. Dialogs open in
  the middle of the window. The window fits a 1366 × 768 screen, and Settings scrolls.
- wsapad's window looks like WSA Settings, next to which you open it: Mica under the whole
  window, the accent shades of Windows (the same colour as the bar in WSA Settings), the name in
  the title bar, and Settings as cards with an icon, a name and what each setting does.
- The card in wsapad's window tells a touch screen from a controller, and when an app of WSA is
  open but WSA does not let `adb` in, it says so and opens WSA's settings, where developer mode
  is turned on.

### Fixed

- A window that you close no longer loses its content from the bottom up before it fades out.
  Android played its own closing animation in the window while Windows closed it; now only
  Windows animates the window ([issue 1](https://github.com/Ognisty321/WSA-AOSP/issues/1)).
- Copying text or a picture, in Android or in Windows, no longer brings up Android's clipboard
  preview over the desktop ([issue 1](https://github.com/Ognisty321/WSA-AOSP/issues/1)).
- `Run.bat` without `-KeepData` starts with fresh Android data again. It made the backup, but
  left the data of the WSA it replaced in place, so Android started on the old data.
- "Local network access" (WSA Settings, Advanced settings, Experimental features) works. With
  it on, Android had no network at all; now it takes the address of the Windows PC in your
  network. It is off by default, and what Windows does not pass in that mode stays so: `ping`
  gets no answer, and while NordVPN is connected on Windows, names do not resolve (they do
  with the switch off).
- Where the windows of two Android apps overlap, a click or a touch (also from wsapad) in the
  shared part goes to the window in front. It went to the window that had been in front
  before, and Windows then brought that one to the front, so the two windows swapped places.
- wsapad takes keys and the mouse only while its controller or touch screen exists in Android.
  With WSA's developer mode off, F8 took them and they went nowhere.
- wsapad: a key held while a game came to the front, or let go after it left, no longer stays
  down in Windows or in the game.
- wsapad: AltGr no longer presses what a profile has on the left Ctrl.
- wsapad, touch controls: a tap pressed again during the one before is no longer lost; a notch
  of the mouse wheel on a repeated tap is one tap; zooming and scrolling with the wheel go on
  when the fingers reach the end of their way; in a portrait game the camera finger stays inside
  the game; when the game's window moves, the fingers are lifted at once and a held joystick goes
  down again in the new place.
- `wsapad.ini`: a `;` in the name of a game, in a window title or in the path of adb is no longer
  the start of a comment; a repeated tap keeps both its count and its rate; an option with a value
  out of range says the range.
- wsapad: the keys that turn the mapping on and free the mouse cannot be keys of a game any more,
  also in a game read from a file or from a BlueStacks keymap. Choosing one of them anew in
  Settings takes it out of the games that used it.
- wsapad: importing a BlueStacks keymap into a game that already has touch controls asks before
  it replaces them. A renamed game keeps its picture. A settings file named on the command line is
  also the one changes are saved to.
- wsapad: the keys shown over a game no longer cover each other where two controls are in one
  place, such as a zoom on a button. The second key stands below the first.

## [20261111.0023] - 2026-11-11

### Improved

- ARM64 apps and games need less processor time. The translator kept every register exact before
  each memory access, in all code, so that a crash handler of the app could go on. Now it does so
  only for code that needs it: code made at run time, Mono and .NET, Go, and any library in which
  it turns out to be needed. Hill Climb Racing 3 uses a quarter less processor time while it
  starts (59-60 s instead of 77-82 s in its first 105 s), and plain computation in ARM code is up
  to twice as fast (matrix multiplication 14.4 instead of 6.6 GFLOPS, an SQLite test 1346 instead
  of 2200 ms).
- ARM64 code written in Go reads the clock ten times faster (`time.Now()` takes 86 ns instead of
  897 ns), and a Go library inside an app is told which processor instructions the translator
  has: its AES-GCM runs at about 1900 MB/s instead of 48 MB/s.

### Fixed

- VPN apps start. Android closed their "Connection request" window at once, because WSA's system
  app forbids VPN settings at every start. Android now asks you before an app may run a VPN, as
  on a phone. HTTP Toolkit's "Android Device via ADB" mode connects as well.
- Android no longer stops because Windows read old memory of the virtual machine. The Windows
  processes that serve the shared folders and the graphics of WSA keep views of the machine's
  memory, and a view went stale when Android gave memory back to Windows and took it again. About
  once in ten days of use the result was that all shared folders stopped and apps hung on their
  files, or that the picture stood still, until WSA was restarted; data copied to or from a
  Windows folder could also come out wrong. Microsoft's WSA has the same fault. The kernel now
  gives those processes only memory that it never frees.
- ARM64 programs written in Go run; they crashed when they started. An app with a Go library
  that is built for debugging no longer dies at its first SHA-256, for example at its first
  HTTPS connection.
- Root variants: Frida attaches to apps and starts them, and so does HTTP Toolkit's "Android App
  via Frida" mode. Both failed with "I/O error".

## [20261108.1547-r2] - 2026-11-08

This build replaces 20261108.1547, which was out for two hours the same day. It has the same
Android image, kernels and root files. Only WSA Tray changed: its amber dot went away when the
virtual machine came up, about 20 s before Android was ready, and now stays until Android has
fully started. In WSA's "Partially running" mode (the default with 16 GB of memory or more) the
icon is grey and says "partially running" while the machine waits for an app. If WSA is turned
off from elsewhere, the stand-by machine too, the dot shows until it is off.

### Added

- WSA Tray: an icon next to the clock shows whether WSA runs (grey while it is off or partially
  running, an amber dot while it starts or turns off). Its menu starts, restarts and turns off
  WSA and opens your Android apps, Files, Android settings and WSA settings; About shows the
  Android, kernel and root versions and copies the build info for bug reports. "Keyboard and
  mouse in games" turns wsapad on and off in the background, and "Set up game controls…" opens
  its window; closing that window leaves the keys on, and the first time a hint says that F8 in
  the game turns them on. It starts at sign-in, and Run.bat starts it after the install. If
  Windows puts the new icon under the ^ arrow, the tray says so once. It speaks every language
  of WSA (55), right to left in Arabic, Persian and Hebrew.
- wsapad has a window: pick a game profile, choose whether Android sees an Xbox, PlayStation
  (DualSense) or Switch Pro controller, and click a button, stick or trigger on the picture of
  that controller to bind keys and mouse buttons to it. Mouse sensitivity, dead zone, curve,
  walk speed and key combos (e.g. LB+Y) are set there too; changes apply at once and are saved
  to `%APPDATA%\wsapad\wsapad.ini`. Games show the button glyphs of the chosen controller,
  and so does the window, which draws each controller with its real shape and buttons: Xbox
  Series, DualSense and Switch 2 Pro.
- wsapad also plays games that know only touch, like BlueStacks does: keys put fingers on the
  game's screen (taps, repeated taps, a WASD joystick, a camera turned by the mouse, aimed
  skills with cancel, swipes, zoom, scroll and sequences), each key either a controller button
  or a touch control. In the window's "Touch" view you place them on a picture of the game
  and drag them around; the mouse can also stay a free cursor whose clicks touch the game. The
  keys show on the game while the mapping is on. Keymaps of BlueStacks 5 (`.cfg`) that you
  have import in one click; a profile can be picked by the game's Android package, and
  `pad = none` leaves out the controller for touch games.

### Changed

- `Run.bat -KeepData` over 20261102.2135 removes the registration of WSA and registers it again,
  because the package has a new app (the tray). Your apps and data stay, but the Android apps
  leave the Start menu until WSA starts the next time.
- Android now pauses apps you leave in the background, usually a minute or two after you minimize
  them, and they continue at once when you come back. The freezer that does this could not work
  in WSA before.
- The root variants come with the newest versions: SukiSU-Ultra v4.3.0-r2, SuSFS v2.4.0,
  KernelSU 32718 (manager v3.3.1-38) and KernelSU-Next 33486 (manager v3.4.2-131). Magisk v31.1,
  Kitsune Mask and Magisk Alpha have no newer release.

### Improved

- Games that set no frame rate of their own answer much faster: from the start of a frame to the
  screen, 50 ms became 11-14 ms in Subway Surfers, 14-18 ms in Hill Climb Racing 3 and 18 ms in
  Angry Birds 2 on a 280 Hz monitor, and 41 ms became 18-25 ms on a 144 Hz monitor, at the same
  frame rate. Fewer than two frames in a hundred land one refresh (3.6 ms) off the even rhythm.
  Other windows keep the full refresh rate of the monitor while such a game is on screen, instead
  of dropping to 56 Hz with it.
- Games that draw in a loop of their own react to a click in 15-17 ms instead of 65 ms: the next
  frame now starts at the display's rhythm, as in other apps, so frames no longer pile up waiting
  for the screen. Right after a game starts or stutters, frames that piled up go out within a
  quarter of a second, where they used to add 12 ms to every click for up to 17 seconds.

### Fixed

- Minimized apps and games stay as you left them. WSA's memory cleanup closed them within 10
  minutes, or at once when you started another app from Windows, and they started anew when you
  brought the window back. Now it only clears apps whose windows you closed.
- WSA no longer gets stuck when it shuts down after a session with games. The virtual machine stayed
  behind (`vmmemWSA`), WSA would not start again and only a Windows restart helped. It happened in
  about half of the test shutdowns after games, and in none of 12 with the fix.
- Every start of WSA showed "Configured virtual_keyboard, layout set to English (US)", whatever
  keyboard Windows uses. The message is gone; you still type with your Windows layout.

## [20261102.2135] - 2026-11-03

First build on GitHub. What it contains is in the [README](README.md#whats-inside).

[Unreleased]: https://github.com/Ognisty321/WSA-AOSP/releases
[20261223.2358]: https://github.com/Ognisty321/WSA-AOSP/releases/tag/20261223.2358
[20261211.0109]: https://github.com/Ognisty321/WSA-AOSP/releases/tag/20261211.0109
[20261209.1908]: https://github.com/Ognisty321/WSA-AOSP/releases/tag/20261209.1908
[20261207.1631]: https://github.com/Ognisty321/WSA-AOSP/releases/tag/20261207.1631
[20261129.1648]: https://github.com/Ognisty321/WSA-AOSP/releases/tag/20261129.1648
[20261124.2016]: https://github.com/Ognisty321/WSA-AOSP/releases/tag/20261124.2016
[20261121.1938]: https://github.com/Ognisty321/WSA-AOSP/releases/tag/20261121.1938
[20261116.1125]: https://github.com/Ognisty321/WSA-AOSP/releases/tag/20261116.1125
[20261112.1628]: https://github.com/Ognisty321/WSA-AOSP/releases/tag/20261112.1628
[20261111.0023]: https://github.com/Ognisty321/WSA-AOSP/releases/tag/20261111.0023
[20261108.1547-r2]: https://github.com/Ognisty321/WSA-AOSP/releases/tag/20261108.1547-r2
[20261102.2135]: https://github.com/Ognisty321/WSA-AOSP/releases/tag/20261102.2135
