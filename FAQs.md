# FAQs

## General Questions

### What is Atoll?
Atoll is a macOS application that transforms the MacBook notch into an interactive command surface for media control, system monitoring, and productivity tools.

### What are the system requirements?
- macOS Sonoma 14.0 or later.
- MacBook with a notch (14-inch and 16-inch MacBook Pro models).
- Xcode 15.0 or later for building from source.

### Is Atoll free to use?
Yes, Atoll is open-source and released under the GPL v3 License.

## Features

### Can I customize the notch interface?
Yes, you can customize the appearance, hover sensitivity, and enabled features in the Settings menu.

### Does Atoll support third-party media players?
Atoll supports media players that integrate with macOS media APIs, including Apple Music, Spotify, and YouTube Music.

### How do I enable system monitoring?
Grant the necessary permissions during the first launch setup. You can enable or disable specific monitoring categories in Settings.

## Troubleshooting

### Why are my stats not updating?
Ensure that monitoring categories are enabled in Settings. Restart the app if the issue persists.

### Why is the color picker not working?
Grant Accessibility permission in System Settings → Privacy & Security → Accessibility. Restart the app after granting permission.

### Why does macOS say Atoll may be malware or "unidentified developer"?
If you built or downloaded an unsigned copy of Atoll, macOS Gatekeeper may block it and label it as from an "unidentified developer." This is expected for unsigned binaries. Ways to allow the app:

- Use System Settings → Privacy & Security → General and click **Open Anyway** for the blocked app message.
- Right-click the `Atoll.app` in Finder and choose **Open**, then confirm the dialog to create a one-time exception.
- Advanced (one-time removal of quarantine):
	```bash
	sudo xattr -rd com.apple.quarantine "/path/to/Atoll.app"
	```

### Why are the stock OSDs displaying even after the HUDs are enabled?

If you have updated the app using git pull and rebuild - macOS doesn't correctly remap the Accessibility permission to Atoll (as the app is unsigned). To resolve, Remove the permission in the Privacy & Security settings → Restart the app → Grant Accessibility permission → Restart again to apply the permission updates.

For more details, refer to the [Troubleshooting](./Troubleshooting) page.