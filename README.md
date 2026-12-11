# Remote for Fire TV

Support page for **Remote for Fire TV**, a Stream Deck plugin by Artifex that controls Amazon Fire TV devices: Fire TV Sticks, the Fire TV Cube and TVs with Fire TV built in. Every remote button, your apps with their own icons, what's playing, power, and Stream Deck + dials. Available on the Elgato Marketplace.

## Get help

- **Found a bug?** [Open a bug report](../../issues/new?template=bug_report.yml).
- **Have an idea?** [Suggest a feature](../../issues/new?template=feature_request.yml).

Please search [existing issues](../../issues) first.

## Requirements

- Windows 10 or later, or macOS 12 or later.
- Stream Deck 7.1 or later.
- A Fire TV running Fire OS on the same network as the computer: any Fire TV Stick (including 4K and 4K Max), the Fire TV Cube, or a TV with Fire TV built in (Fire TV Omni, Insignia, Toshiba, Hisense and others).
- **Not supported:** the Fire TV Stick 4K Select and other models running Vega OS (their software version starts with "1."). They don't offer ADB, which the plugin needs.

## Setup

**1. Turn on ADB debugging on the Fire TV (once).** ADB is the connection Amazon provides for computers to talk to a Fire TV.

1. On the Fire TV, open **Settings → My Fire TV** (on some models **Device & Software**) **→ About**.
2. Highlight the first line, your Fire TV's name, and press **Select** on the remote **7 times**, until a message says you're a developer. (If it says you already are, go on.)
3. Press **Back**. Open **Developer Options** and turn **ADB debugging** on.

On older Fire TVs, Developer Options is already in My Fire TV: skip step 2.

**2. Pair it on Stream Deck.**

1. Drag any **Remote for Fire TV** action onto a key, for example **Remote Button**.
2. In its settings, click **Search**, choose your Fire TV and click **Pair**. If nothing is found, type its IP address and click **Search** again. The IP address is in **Settings → My Fire TV → About → Network**.
3. The TV shows **"Allow USB debugging?"**. Choose **OK** (tick **Always allow from this computer** first, if it's offered). You won't be asked again.
4. Choose what the key does. Add more keys for other actions; they all share the pairing.

**More than one Fire TV?** Click **Add a Fire TV** in any key's settings and pair it the same way. Each key or dial then has a **Control** menu for choosing its Fire TV; the first one paired is the default.

**To turn the TV on and off with the Fire TV**, keep **HDMI CEC Device Control** on (Settings → Display & Sounds).

## The actions

| Action | What it does |
|---|---|
| **Remote Button** | Any button of the Fire TV remote: arrows, Select, Back, Home, Menu, Settings, Search, your apps, recent apps, playback, subtitles and numbers; on TVs with Fire TV built in also volume, mute, the inputs, Live TV, guide and channels. Can also type text into a search box or open a link (for example a YouTube video). Optional **Hold** and **Double press** commands. |
| **Power** | Power on / off, power on, or power off. A green dot shows while the Fire TV is on. |
| **Volume** | For TVs with Fire TV built in: volume up or down (hold to repeat), mute, or a set level. The key shows the volume. |
| **Open App** | Opens an app installed on your Fire TV, or a YouTube video or link. The key shows the app's icon, with a bar while it's on screen. |
| **Now Playing** | Shows the app, the title, the time and whether it's playing. Press to play or pause; hold to go back to the app. |
| **Input** | HDMI 1–4, Live TV or the input list, on TVs with Fire TV built in. |
| **TV Dial** (Stream Deck +) | Navigation, playback (with what's playing on the touch strip), your apps or fast scrolling; on TVs with Fire TV built in also volume and channels. |

## Troubleshooting

- **Search says "ADB off":** turn on ADB debugging on that Fire TV (Setup, step 1), then search again.
- **Search finds nothing:** make sure the Fire TV is on and on the same network as the computer, then type its IP address and search again. Some routers and mesh Wi-Fi systems block automatic discovery.
- **No "Allow USB debugging?" message, or pairing fails:** wake the Fire TV (press Home on its remote) and click **Pair** again. If you chose Cancel by mistake, pair again and choose OK.
- **Keys say "Pair again":** the Fire TV forgot the computer (for example after a reset, or after **Revoke USB debugging authorizations** in Developer Options). Click **Forget**, then pair again.
- **Keys say "Fire TV is off" while it's on:** its IP address may have changed. Reserve a fixed IP address for it in your router, then click **Forget** and pair again.
- **Power on doesn't work after a long time asleep:** a Fire TV in deep sleep leaves the network. Press a button on its remote once; a Fire TV on Ethernet may also wake with Wake-on-LAN.
- **The TV doesn't turn off or on with the Fire TV:** turn on **HDMI CEC Device Control** on the Fire TV, and the HDMI-CEC setting on your TV (each brand names it differently, for example Anynet+, Bravia Sync or SimpLink).
- **Volume says "TVs only":** Fire TV Sticks and the Cube don't let their volume be changed this way, so use your TV's or soundbar's volume.
- **Now Playing shows nothing while something plays:** the app on screen doesn't report what it plays. Most video and music apps do.
- **An app shows a tile with its initials instead of its icon:** some apps store their icon in a way the plugin can't read. The key still opens the app.
- **Windows asks whether to allow network access:** choose **Allow** so the plugin can find and control your Fire TV on your local network.

When reporting a bug, attach the latest log from:

- **macOS:** `~/Library/Application Support/com.elgato.StreamDeck/Plugins/com.johnlee.firetvremote.sdPlugin/logs/`
- **Windows:** `%APPDATA%\Elgato\StreamDeck\Plugins\com.johnlee.firetvremote.sdPlugin\logs\`

## Privacy

The plugin collects no personal data. It connects only to your Fire TV, on your local network. See the [Privacy Policy](PRIVACY.md).

## Open-source software

The plugin includes open-source software; see `THIRD_PARTY_NOTICES.txt` inside the plugin.

---

Amazon, Fire, Fire TV and all related logos are trademarks of Amazon.com, Inc. or its affiliates. This plugin is not affiliated with, sponsored by, or endorsed by Amazon. App names and icons belong to their owners.
