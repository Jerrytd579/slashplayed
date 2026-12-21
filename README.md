# Slashplayed Touch

This fork integrates [Slashplayed Enhanced](https://github.com/rollarz/slashplayed-enhanced) touch controls
into [Slashplayed](https://github.com/paulstraw/slashplayed). **[Download the Windows build](https://github.com/Jerrytd579/slashplayed/releases/latest)**
and follow the [Windows installation steps](#install-from-windows) to get touch controls on your iPhone or iPad.

**World of Warcraft on your iPad, iPhone, and Apple Vision Pro.**

Slashplayed runs Blizzard's official Mac client, unmodified, directly on your device. Its Apple
Silicon code runs natively, and missing macOS frameworks are translated to their mobile OS
equivalents. Set up over USB, then play untethered.

<p align="center">
  <img src="site/start-screen.png" width="720" alt="The Slashplayed start screen on an iPhone: the S medallion over the word Slashplayed, and buttons for Classic Era, TBC Anniversary, MoP Classic, and Retail">
</p>

> **Unofficial and at your own risk.** Slashplayed isn't affiliated with or endorsed by Blizzard
> Entertainment. It includes no Blizzard files: the game downloads from Blizzard, and you need your
> own Battle.net account and subscription. Blizzard doesn't support playing this way, and your
> account could be actioned. It's early, and a game patch can break it until Slashplayed catches up.

## Games and devices

Every World of Warcraft game Battle.net offers for the Mac: **Classic Era** (Hardcore and Season of
Discovery included: switch the game mode in game), **TBC Anniversary**, **Mists of Pandaria
Classic**, and **Retail**. They run on an **iPad** with M1 or later (or the iPad (A16) or the A17
Pro iPad mini), an **iPhone 13 Pro**, **iPhone 14**, or later, and **Apple Vision Pro**. The 6 GB
ones (the iPhone 13 Pro, 13 Pro Max, 14, 14 Plus, 14 Pro, 14 Pro Max, 15, and 15 Plus, and the iPad
(A16)) run the Classic games but not Retail, which needs more memory than they give one app.
In-game voice chat isn't supported on the device yet
([#12](https://github.com/paulstraw/slashplayed/issues/12)).

## Requirements

- For the Touch download, a **Windows x64 PC**, **Apple Devices** from the Microsoft Store, and a
  USB data cable. No Mac or Xcode is needed. Vision Pro requires an Apple Silicon Mac with macOS 15
  or later and Xcode.
- An **Apple ID**. Free accounts sign the app for 7 days. A paid Apple Developer Program membership
  signs it for a year.
- Your device on **iPadOS 26, iOS 26, or visionOS 27**. Setup walks you through pairing it with the
  computer and turning on Developer Mode.
- A **Battle.net account** with an active World of Warcraft subscription. The game doesn't need to be
  installed on your computer.
- On a Vision Pro, a **hardware keyboard** for typing in the game, which has no on-screen keyboard
  there (an iPad or iPhone has one). On an iPhone, a mouse needs AssistiveTouch on, with its Perform Touch
  Gestures off.
- A **loopback VPN on the device**, turned on when the game starts: a VPN that sends 10.7.0.1 back to
  the device itself, so Slashplayed's helper reaches the device's own developer services through it.
  Only the iPad, iPhone, or Vision Pro needs it; the Mac, PC, or Linux computer doesn't. **With a paid
  Apple Developer Program team, Slashplayed has its own** and turns it on itself: the first time, tap
  **Allow** when the device asks to add Slashplayed's VPN configuration, and there's nothing else to
  install. A free Apple Account can't have it (Apple refuses Personal Teams the Network Extensions
  capability), so it needs a VPN app. Slashplayed turns on [LocalDevVPN](https://apps.apple.com/app/id6755608044) itself when it's installed, but Apple
  took LocalDevVPN off the App Store in December 2026
  ([#171](https://github.com/paulstraw/slashplayed/issues/171)): if you had it before, redownload it
  from your App Store purchases (App Store > your account > Purchased). Without it, use
  [WireGuard](https://apps.apple.com/app/wireguard/id1441195209), free on the App Store: Slashplayed makes
  its tunnel on the device and hands it over, though it can't turn WireGuard on for you
  ([Using WireGuard](docs/guide.md#using-wireguard)). Any other loopback VPN works too: turn it on in its
  own app when Slashplayed asks. It works only on Wi-Fi, not over cellular data.
- **Free space** on the device:

  | Game | Space |
  |---|---|
  | Classic Era | ~25 GB |
  | Classic Era + TBC Anniversary | ~37 GB |
  | Mists of Pandaria Classic | ~150 GB |
  | Retail | ~150 GB |

  A game grows toward these sizes as you play. Retail on an iPad or iPhone needs a 512 GB device
  with 8 GB of memory or more.

## Get started

### Install from Windows

1. Install **Apple Devices** from the Microsoft Store. Connect your iPhone or iPad over USB,
   unlock it, and tap **Trust** if prompted. Check that it appears in Apple Devices.
2. Open [this fork's latest release](https://github.com/Jerrytd579/slashplayed/releases/latest).
   Under **Assets**, download the ZIP named `Slashplayed-Touch-…-Windows-x64.zip`.
   The **Source code** archives don't contain the installer.
3. Right-click the downloaded ZIP and choose **Extract All…**. Keep the extracted files together.
   Leave `slashplayed-device-kit.zip` zipped inside that folder.
4. Double-click **`Install-Touch.cmd`** in the extracted folder. It verifies the bundled Touch
   device kit and opens Slashplayed Companion with that kit selected. Opening
   `Slashplayed Companion.exe` directly skips this step.
5. In Companion, select your device, sign in with your Apple ID, and choose **Install**.
   Follow the prompts until setup finishes. If prompted, enable **Settings → Privacy & Security →
   Developer Mode** on the device, restart it, and confirm.
6. On Wi-Fi, open **Slashplayed** on the device and follow the loopback VPN prompts.
   With a free Apple ID, see [Using WireGuard](docs/guide.md#using-wireguard). Tap a game to
   download it from Blizzard, then sign in with your Battle.net account.

**Troubleshooting**

- **“This build has no device kit pinned”** — Close Companion and run `Install-Touch.cmd` from
  the extracted folder. If verification fails, extract the entire release ZIP again.
- **“Couldn't reach usbmuxd”** — Check that Apple Devices can see the unlocked device, even if
  it already appears in File Explorer. Reconnect the USB cable, accept any trust prompt, and retry.
- **Signing expired** — Reconnect the device and run `Install-Touch.cmd` again to re-sign it.

For screenshots, start at [Your device](docs/setup-without-a-mac.md#your-device) after opening Companion.

### On a Mac

The Mac and Linux downloads below install upstream Slashplayed without this fork's touch controls.

1. Download **Slashplayed Companion** from the
   [latest release](https://github.com/paulstraw/slashplayed/releases/latest) and drag it to
   Applications.
2. Open it. Its setup assistant walks you through Xcode, your Apple ID, your device, the loopback VPN,
   and your games, then installs Slashplayed on the device.
3. Open Slashplayed on the device and tap a game. The first start takes a few minutes while the game
   downloads its data from Blizzard; after that, it fetches each zone as you reach it.
4. Sign in with your Battle.net email and password. Slashplayed keeps them in the device's keychain,
   so you sign in once. Type an authenticator code on a hardware keyboard, or on an iPad or iPhone, the
   on-screen keyboard (tap the code's box, then the keyboard button in the top right corner).
5. From then on, play from the device alone. When Blizzard patches a game, the device updates it
   itself, or the companion's next Play copies the new version over.

### On Linux

For upstream Slashplayed, follow [Setting up without a Mac](docs/setup-without-a-mac.md).
The experimental Linux Companion requires `usbmuxd` and supports iPhone and iPad.

### Playing

Leaving the game for more than about 30 seconds (closing its window, taking off the headset, or
switching apps) can disconnect it. Use **Exit** or **Log Out** first to keep that session's settings.

The [guide](docs/guide.md) covers the rest: playing from the Mac, copying game files over, addons,
and free and paid Apple IDs. Something wrong? See [troubleshooting](docs/troubleshooting.md), then
[report an issue](https://github.com/paulstraw/slashplayed/issues/new/choose) with the zip from the
Mac companion's **Help > Export Diagnostics…**, or what the Windows and Linux companion's **Copy
Details** copies.

## How it works

The companion builds Slashplayed, signs it with your Apple ID, and installs it. The game itself is never
changed or signed: the companion downloads the Mac client from Blizzard and copies it to the device as it
is, or the device downloads it itself, and Slashplayed loads it with a loader of its own. On the device,
the shims stand in for AppKit, CoreAudio, and the other macOS frameworks, and a small helper prepares the
client's executable memory under TXM at each launch (that's what the loopback VPN is for).
[How Slashplayed works](docs/architecture.md) is the overview, [the internals](docs/internals/README.md)
have each part in detail, and [research.md](docs/research.md) the experiments behind it.

## Contributing

Bug reports, patch reports, and pull requests are welcome: [CONTRIBUTING.md](CONTRIBUTING.md) covers
them and building from source. Report security issues privately, as [SECURITY.md](SECURITY.md)
explains.

## License

[MIT](LICENSE). Copyright (c) 2026 Straw Dynamics. The third-party licenses ship in the companion
(About Slashplayed Companion > Acknowledgements) and in the device app.

World of Warcraft and Battle.net are trademarks of Blizzard Entertainment, Inc. Apple Vision Pro,
iPad, iPhone, visionOS, iPadOS, iOS, macOS, and Xcode are trademarks of Apple Inc.
