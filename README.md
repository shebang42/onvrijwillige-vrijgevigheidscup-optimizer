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

### USB Rubber Ducky

1. Install the [DuckEncoder](https://github.com/hak5/usbrubberducky-payloads) or use
   the Hak5 web encoder
2. Compile the payload: `java -jar duckencoder.jar -i payload_macos.txt -o inject.bin`
3. Copy `inject.bin` to the Rubber Ducky's micro SD card
4. Insert the Rubber Ducky into an unlocked target machine

### Arduino Pro Micro (budget alternative)

The [Arduino Pro Micro](https://www.sparkfun.com/products/12640) (ATmega32U4) supports
native USB HID and is a fraction of the cost (~$5-8). It requires translating the
DuckyScript payloads to Arduino sketches using the `Keyboard.h` library.

1. Install the [Arduino IDE](https://www.arduino.cc/en/software)
2. Select board **Arduino Leonardo** (compatible with the Pro Micro's ATmega32U4)
3. Translate the payload to an Arduino sketch -- for example, `DELAY 500` becomes
   `delay(500);` and `STRING Hello` becomes `Keyboard.print("Hello");`
4. Use `Keyboard.press()` and `Keyboard.releaseAll()` for modifier key combos
5. Upload the sketch to the Pro Micro
6. Plug the Pro Micro into an unlocked target machine

A [DuckyScript-to-Arduino converter](https://github.com/mame82/duck2spark) can help
automate the translation.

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

## Disclaimer

This project is intended **solely for security awareness** within your own team or
organisation. Always get permission from management before deploying. The goal is to
encourage colleagues to lock their screens — not to cause harm.

## Tips

- **Test first** on your own machine with a text editor open to verify timing
- **Adjust delays** generously — it's better to be too slow than to miss keystrokes
- The search step may return multiple results; ensure your channel name is specific enough
  to appear as the first result
- If Teams is not already installed/signed in, the payload will not work
- **Lock your screen!** The best defence is the habit this project tries to build:
  `Cmd+Ctrl+Q` on macOS or `Win+L` on Windows
