# Onvrijwillige Vrijgevigheidscup Optimizer

USB Rubber Ducky payloads for security awareness: if you leave your laptop unlocked,
a friendly message gets sent to your team announcing you'll bring cake next week.

## Payloads

| File | Platform | Description |
|------|----------|-------------|
| `payload_macos.txt` | macOS | Opens Teams via Spotlight, navigates to channel, sends message |
| `payload_windows.txt` | Windows | Opens Teams via Start menu search, navigates to channel, sends message |

## Configuration

Before deploying, customize these values in the payload files:

1. **Channel name** - Replace `General` with your team's channel name
2. **Message text** - Modify the `STRING` line with your preferred message
3. **Delays** - Adjust `DELAY` values (in milliseconds) based on target machine speed.
   Slower machines may need longer delays for Teams to load.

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

## Tips

- **Test first** on your own machine with a text editor open to verify timing
- **Adjust delays** generously - it's better to be too slow than to miss keystrokes
- The search step may return multiple results; ensure your channel name is specific enough
  to appear as the first result
- If Teams is not already installed/signed in, the payload will not work
