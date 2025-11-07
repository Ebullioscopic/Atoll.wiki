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

### Why are the stock OSDs displaying even after the HUDs are enabled?

If you have updated the app using git pull and rebuild - macOS doesn't correctly remap the Accessibility permission to Atoll (as the app is unsigned). To resolve, Remove the permission in the Privacy & Security settings → Restart the app → Grant Accessibility permission → Restart again to apply the permission updates.

For more details, refer to the [Troubleshooting](./Troubleshooting) page.