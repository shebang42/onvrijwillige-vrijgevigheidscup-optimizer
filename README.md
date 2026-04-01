# Onvrijwillige Vrijgevigheidscup Optimizer

USB Rubber Ducky payloads for security awareness: if you leave your laptop unlocked,
a friendly message gets sent to your team announcing you'll bring cake next week.

## Payloads

| File | Platform | Description |
|------|----------|-------------|
| `payload_macos.txt` | macOS | Opens Teams via Spotlight, navigates to channel, sends message |
| `payload_windows.txt` | Windows | Opens Teams via Start menu search, navigates to channel, sends message |
| `payload_macos_mail.txt` | macOS | Sends email via Apple Mail |
| `payload_macos_outlook.txt` | macOS | Sends email via Microsoft Outlook for Mac |
| `payload_windows_outlook.txt` | Windows | Sends email via Microsoft Outlook |

## Configuration

Before deploying, customize these values in the payload files:

1. **Channel/Recipient** - Replace `General` (Teams) or `team@example.com` (email) with your target
2. **Message text** - Modify the `STRING` lines with your preferred message
3. **Delays** - Adjust `DELAY` values (in milliseconds) based on target machine speed.
   Slower machines may need longer delays for the app to load.

## How to use

1. Install the [DuckEncoder](https://github.com/hak5/usbrubberducky-payloads) or use
   the Hak5 web encoder
2. Compile the payload: `java -jar duckencoder.jar -i payload_macos.txt -o inject.bin`
3. Copy `inject.bin` to the Rubber Ducky's micro SD card
4. Insert the Rubber Ducky into an unlocked target machine

## Keyboard shortcut reference

### macOS (Teams)
- `Cmd+Space` - Open Spotlight
- `Cmd+E` - Search in Teams
- `Cmd+Shift+M` - Focus compose box

### Windows (Teams)
- `Win` - Open Start/Search
- `Ctrl+E` - Search in Teams
- `Alt+Shift+C` - Focus compose box

### macOS (Mail)
- `Cmd+N` - New message
- `Cmd+Shift+D` - Send message

### macOS (Outlook)
- `Cmd+N` - New message
- `Cmd+Enter` - Send message

### Windows (Outlook)
- `Ctrl+N` - New message
- `Ctrl+Enter` - Send message

## Tips

- **Test first** on your own machine with a text editor open to verify timing
- **Adjust delays** generously - it's better to be too slow than to miss keystrokes
- The search step may return multiple results; ensure your channel name is specific enough
  to appear as the first result
- If Teams is not already installed/signed in, the payload will not work
