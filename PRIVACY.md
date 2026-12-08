# Privacy Policy

**Remote for Fire TV** (Stream Deck plugin), published by Artifex.
Effective date: December 8, 2026.

## Summary

The plugin does not collect, sell, or share personal data, and it sends nothing to us. Everything stays on your local network, between your computer and your Fire TV. The plugin makes no connections to the internet.

## What the plugin stores, and where

The plugin saves the following in Stream Deck's settings on your computer:

- Each Fire TV you paired: its name, model, IP address, network (MAC) addresses, its Android identifier, and whether it's a TV.
- A key the plugin makes for itself (an RSA key). When you allow the computer on the Fire TV ("Always allow from this computer"), the Fire TV remembers this key, so it doesn't ask again. The key never leaves your computer; only its public part is shown to the Fire TV.
- The names of the apps on your Fire TV, read from the apps themselves.
- What you chose for each key or dial, for example "Volume up" or an app to open, and for app keys the app's name and icon, so the key looks right while the Fire TV is off.

This information never leaves your computer except as described below. To delete it, click **Forget** next to a Fire TV in any key's settings, or uninstall the plugin. To also remove the computer's access on the Fire TV, choose **Revoke USB debugging authorizations** in its Developer Options, or turn ADB debugging off.

## Network use

The plugin communicates only with Fire TVs on your local network:

- **Search** sends standard discovery messages (SSDP and mDNS) on your local network to find Fire TVs, or checks the IP address you enter.
- **Pair**, every key press and every dial turn send commands directly to your Fire TV over ADB. While a key or dial is on your Stream Deck, the plugin asks the Fire TV every couple of seconds for its state (whether it's on, the app on screen, and on TVs the volume) and, for Now Playing keys, what's playing (the app, the title and the position).
- **Open App** reads the list of installed apps and, from each app on the Fire TV, its name and icon.
- **Power on** may send a Wake-on-LAN packet on your local network.

The plugin contains no analytics, tracking, or advertising, and uses no server of ours.

## Logs

Stream Deck keeps a plugin log on your computer to help diagnose problems:

- macOS: `~/Library/Application Support/com.elgato.StreamDeck/Plugins/com.johnlee.firetvremote.sdPlugin/logs/`
- Windows: `%APPDATA%\Elgato\StreamDeck\Plugins\com.johnlee.firetvremote.sdPlugin\logs\`

The log can include your Fire TV's name and IP address and messages about commands that failed. It never includes the plugin's key or what you watch. The log stays on your computer unless you choose to share it.

## Support requests

If you open an issue in this repository, the issue and anything you attach to it (such as a log) are **public on GitHub** and subject to [GitHub's Privacy Statement](https://docs.github.com/site-policy/privacy-policies/github-general-privacy-statement). Remove anything you don't want to share before posting.

## Purchases

Purchases on the Elgato Marketplace are handled by Elgato (Corsair) and its payment processor, Stripe. We do not receive your payment details. Elgato's privacy policy and [Stripe's Privacy Policy](https://stripe.com/privacy) describe how they handle your data.

## Changes

If this policy changes, the updated version will be posted here with a new effective date.

## Contact

Questions about this policy: [open an issue](https://github.com/hjlee918/remote-for-fire-tv-support/issues).
