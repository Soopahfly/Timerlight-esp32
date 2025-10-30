# ESP32 Simple Bedroom Clock

A smart LED bedroom clock for ESP32 D1 Mini with customizable wake/sleep colors, smooth transitions, and terminal control.

![Version](https://img.shields.io/badge/version-1.8.0-blue)
![MicroPython](https://img.shields.io/badge/MicroPython-1.26+-green)
![Platform](https://img.shields.io/badge/platform-ESP32-orange)

## Features

- 🌈 **Customizable Colors** - 25+ named colors or custom RGB values
- 🌅 **Wake Transition** - Gradual color change from sleep to wake color
- 🌙 **Bedtime Mode** - Smooth transition to sleep with optional flash reminders
- 💡 **Separate Brightness** - Different brightness for day (100%) and night (30%)
- 📡 **WiFi Auto-Sync** - Automatic time sync via NTP with auto-retry
- 🔄 **Rainbow Animation** - Visual feedback during WiFi connection
- ⚠️ **Error Indicators** - Red flashing when no time source available
- 🕐 **DST Support** - Automatic Daylight Saving Time adjustment (US, EU, UK, AU)
- 📟 **Terminal Commands** - Live configuration changes without code upload
- 🧪 **Transition Testing** - Preview transitions before setting times

## Hardware Requirements

- **ESP32 D1 Mini** (Wemos) or compatible ESP32 board
- **NeoPixel LED Ring/Strip** (WS2812B or similar)
- **Power Supply** - USB power bank or 5V adapter
- **Optional: DS3231 RTC Module** - For accurate timekeeping without WiFi

## Wiring

```
ESP32 D1 Mini → NeoPixel LEDs
GPIO2 (D4)    → DIN (Data In)
5V            → VCC
GND           → GND

Optional DS3231 RTC:
GPIO21        → SDA
GPIO22        → SCL
3.3V          → VCC
GND           → GND
```

## Quick Start

### 1. Install MicroPython on ESP32

Download the latest MicroPython firmware from [micropython.org](https://micropython.org/download/ESP32_GENERIC/)

Flash to ESP32:
```bash
esptool.py --port COM# erase_flash
esptool.py --port COM# write_flash -z 0x1000 firmware.bin
```

### 2. Upload Code

Upload `Timerclock_ESP32_Simple.py` to your ESP32 as `main.py`:

Using Thonny IDE:
- Open the file
- Click "File" → "Save as..."
- Select "MicroPython device"
- Save as `main.py`

Using command line:
```bash
ampy --port COM# put Timerclock_ESP32_Simple.py main.py
```

### 3. Configure Settings

Edit the configuration section at the top of the file:

```python
# WiFi Settings
WIFI_SSID = "YourNetworkName"
WIFI_PASSWORD = "YourPassword"

# LED Settings
NUM_LEDS = 12                  # Number of LEDs
WAKE_BRIGHTNESS = 100          # Day brightness (%)
SLEEP_BRIGHTNESS = 30          # Night brightness (%)
LED_COLOR_ORDER = "RGB"        # or "GRB" for WS2812B

# Time Settings
WAKE_TIME = "07:00"
BEDTIME = "21:00"

# Colors
SLEEP_COLOR = "red"            # Nighttime color
WAKE_COLOR = "green"           # Daytime color
```

### 4. Power On

- Connect ESP32 to power
- LEDs will show RGB color test
- Rainbow animation during WiFi connection
- Normal operation begins once connected

## Terminal Commands

While the clock is running, you can type commands to change settings live:

### Color Commands
```
sleep blue          # Change sleep color
wake yellow         # Change wake color
colors              # List all available colors
```

### Brightness Commands
```
wakebright 80       # Set day brightness to 80%
sleepbright 10      # Set night brightness to 10%
```

### Time Commands
```
waketime 07:30      # Set wake time
bedtime 21:30       # Set bedtime
waketrans 45        # Set wake transition duration (minutes)
bedtrans 60         # Set bedtime transition duration (minutes)
```

### Test Commands
```
testwake            # Preview wake transition (10s transition + 30s hold)
testbed             # Preview bedtime transition (10s transition + 30s hold)
```

### Info Commands
```
status              # Show all current settings
help                # Show command list
```

## Available Colors

**Basic Colors:**
red, orange, yellow, lime, green, cyan, blue, purple, magenta, pink, white, off

**Warm/Cool:**
warm_white, cool_white, soft_white

**Extended Palette:**
deep_orange, sky_blue, deep_blue, forest_green, lavender, coral, turquoise, amber, mint, peach, rose, gold, silver, indigo, teal, maroon, olive, navy, crimson, violet

**Custom RGB:**
You can also use RGB values: `[255, 128, 0]`

## How It Works

### Daily Cycle

```
00:00 ━━━━━━━━━━━━━━━━ Sleep Color (dim)
06:30 ━━━━━━━━━━━━━━━━ Wake Transition Starts
      ▼ Gradual change
07:00 ━━━━━━━━━━━━━━━━ Wake Color (bright)
      ...
19:30 ━━━━━━━━━━━━━━━━ Bedtime Transition Starts
      ▼ Gradual change + flash reminders
20:00 ━━━━━━━━━━━━━━━━ Sleep Color (dim)
```

### Brightness Transitions

Both color AND brightness transition smoothly:
- Wake transition: 30% → 100% brightness + sleep color → wake color
- Bedtime transition: 100% → 30% brightness + wake color → sleep color

### Flash Reminders

During bedtime transition, LEDs flash every 5 minutes (configurable) to remind you it's bedtime!

## WiFi Behavior

- **On startup**: Rainbow animation while connecting
- **If connection fails**: Red flashing + auto-retry every 60 seconds
- **When WiFi available**: Automatic reconnection and time sync
- **Without WiFi**: Clock continues with manual time or DS3231 RTC

## Troubleshooting

### WiFi Won't Connect

1. Check SSID and password are correct (case-sensitive)
2. Ensure network is **2.4GHz** (ESP32 doesn't support 5GHz)
3. Check router isn't using MAC filtering
4. Try disabling "band steering" on router
5. Check logs for specific error codes

### Colors Are Wrong

1. Run the startup color test (RED → GREEN → BLUE)
2. If colors are swapped, change `LED_COLOR_ORDER`:
   - If test shows GREEN → RED → BLUE, use `"GRB"`
   - If test shows correct colors, use `"RGB"`

### LEDs Too Bright at Night

Adjust sleep brightness:
```
sleepbright 10      # Try 10% brightness
```
Or edit in code:
```python
SLEEP_BRIGHTNESS = 10
```

### Time is Wrong

1. Check `UTC_OFFSET_HOURS` setting
2. Verify DST settings for your region
3. Check if time synced successfully from NTP
4. Consider adding DS3231 RTC module

## Advanced Features

### DST (Daylight Saving Time)

Automatic DST adjustment for major regions:
```python
DST_ENABLED = True
DST_REGION = "US"      # Options: "US", "EU", "UK", "AU"
```

### DS3231 RTC Module

For accurate timekeeping without WiFi:
```python
USE_EXTERNAL_RTC = True
I2C_SDA_PIN = 21
I2C_SCL_PIN = 22
```

### Flash Reminders

Customize bedtime flash reminders:
```python
FLASH_REMINDERS = True
FLASH_INTERVAL_MINUTES = 5     # Flash every 5 minutes
FLASH_DURATION_SECONDS = 3     # Flash for 3 seconds
FLASH_BRIGHTNESS = 100         # Flash at full brightness
```

## Version History

### v1.8.0 (Current)
- Separate wake and sleep brightness settings
- Brightness transitions during wake/bedtime
- New commands: wakebright, sleepbright

### v1.7.1
- Enhanced test commands with 30-second hold periods
- Better transition preview experience

### v1.7.0
- Added transition test commands (testwake, testbed)
- Visual feedback with emoji indicators

### v1.6.0
- Time commands: waketime, bedtime, waketrans, bedtrans
- Status command for viewing all settings

### v1.5.0
- Terminal command interface for live changes
- Non-blocking input system

### v1.4.0
- Automatic WiFi retry every 60 seconds
- Countdown timer for retry attempts

### v1.3.0
- Fixed WiFi connection detection using isconnected()
- Rainbow animation during WiFi connection
- Red flashing error indicator

See full changelog in source file.

## Contributing

Contributions welcome! Please open an issue or pull request.

## License

MIT License - Feel free to modify and distribute.

## Credits

Created for ESP32 D1 Mini bedroom clock project.
Based on original Raspberry Pi Pico version.

## Support

For issues, questions, or feature requests, please open an issue on GitHub.

---

**Enjoy your smart bedroom clock!** 🌅🌙
