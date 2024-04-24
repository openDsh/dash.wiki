# Displays
## Waveshare 8" IPS HDMI Capacitive Touch Display 8" (8DP-CAPLCD)

### Compatibility
- Tested with Raspberry Pi 4B
  - Touchscreen works.
  - Brightness control using [ddcutil](https://www.ddcutil.com/) works.

### Configuration
- Worked out of the box.

### Troubleshooting
Black borders on display
- Add `overscan_scale=1` to your config.txt file.
- Make sure `disable_overscan=1` is commented out.
