# qeglfs-config

A CLI tool for generating Qt6 EGLFS KMS/DRM configuration files (`kms.config`).

## Overview

This tool detects DRM/KMS system configuration (devices, connectors, modes, render nodes) and generates JSON configuration files for Qt6's EGLFS platform plugin.

## Installation

```bash
# Make executable
chmod +x qeglfs-config

# Optionally copy to PATH
sudo cp qeglfs-config /usr/local/bin/
```

## Usage

```bash
# Basic usage: output config to stdout
./qeglfs-config

# Write config to file
./qeglfs-config -o kms.config

# Verbose system information
./qeglfs-config -v

# Interactive mode
./qeglfs-config -i
```

### Display Selection

```bash
# Set primary display
./qeglfs-config --primary HDMI-1

# Clone (mirror) displays
./qeglfs-config --clone DP-1:HDMI-1
```

### Headless Mode

For GPU compute or off-screen rendering without a display:

```bash
./qeglfs-config --headless 1920x1080
```

This automatically uses a DRM render node (`/dev/dri/renderD*`).

### DRM Atomic Options

For use with `QT_QPA_EGLFS_KMS_ATOMIC=1`:

```bash
# Smaller framebuffer than screen resolution
./qeglfs-config --size 1280x720

# Specify pixel format
./qeglfs-config --format argb8888

# Combined
./qeglfs-config --size 1280x720 --format argb8888
```

### Touch Input Mapping

For multi-screen setups with touchscreens:

```bash
./qeglfs-config --touch HDMI-1:/dev/input/event5
```

## Options

| Option | Description |
|--------|-------------|
| `-o, --output FILE` | Write config to file instead of stdout |
| `-v, --verbose` | Show verbose system information |
| `-i, --interactive` | Interactively configure displays |
| `-p, --primary NAME` | Set primary display by connector name |
| `-c, --clone SRC:DST` | Clone SRC display to mirror DST |
| `-t, --touch CONN:DEV` | Map touch device to display |
| `--device PATH` | Use specific DRM device |
| `--hwcursor` | Enable hardware cursor |
| `--no-hwcursor` | Disable hardware cursor |
| `--pbuffers` | Enable pbuffer surfaces |
| `--separate-screens` | Use separate screens instead of virtual desktop |
| `--headless WxH` | Enable headless mode with virtual size |
| `--keep-disconnected` | Do not disable disconnected outputs |
| `--size WxH` | Framebuffer size (DRM atomic) |
| `--format FORMAT` | Pixel format (DRM atomic) |

## Output

The tool outputs:
- **stderr**: System information and interactive prompts
- **stdout**: JSON configuration (wrapped in markdown code block)

Example output:

```
DRM/KMS System Information
==================================================

Device: /dev/dri/card0
  Driver: i915
  Connectors:
    [✗] DP-1 (disconnected)
    [✓] HDMI-1 (connected)
        Physical: 530x300 mm
        Modes: 12 available
        Preferred: 1920x1080@60Hz

```json:/etc/kms.config
{
  "device": "/dev/dri/card0",
  "outputs": [
    {
      "name": "DP-1",
      "mode": "off"
    },
    {
      "name": "HDMI-1",
      "mode": "preferred",
      "primary": true,
      "physicalWidth": 530,
      "physicalHeight": 300,
      "virtualIndex": 0
    }
  ]
}
```

## Using with Qt6

1. Generate the config:
   ```bash
   ./qeglfs-config -o /etc/kms.config
   ```

2. Set the environment variable:
   ```bash
   export QT_QPA_EGLFS_KMS_CONFIG=/etc/kms.config
   ```

3. Run your Qt application:
   ```bash
   ./myapp -platform eglfs
   ```

### Additional Qt Environment Variables

| Variable | Description |
|----------|-------------|
| `QT_QPA_EGLFS_KMS_CONFIG` | Path to the generated config file |
| `QT_QPA_EGLFS_KMS_ATOMIC` | Set to 1 for atomic DRM API |
| `QT_QPA_EGLFS_ALWAYS_SET_MODE` | Force video mode setting on startup |

## Configuration File Format

The generated JSON follows the Qt6 EGLFS KMS configuration format:

```json
{
  "device": "/dev/dri/card0",
  "hwcursor": true,
  "pbuffers": false,
  "outputs": [
    {
      "name": "HDMI-1",
      "mode": "preferred",
      "primary": true,
      "physicalWidth": 530,
      "physicalHeight": 300,
      "virtualIndex": 0
    }
  ]
}
```

### Output Properties

| Property | Description |
|----------|-------------|
| `name` | Connector name (e.g., HDMI-1, DP-1, eDP-1) |
| `mode` | Resolution mode: `preferred`, `current`, `off`, `skip`, `WxH`, `WxH@Hz` |
| `primary` | Mark as primary display |
| `physicalWidth/Height` | Physical dimensions in mm |
| `virtualIndex` | Position in virtual desktop |
| `clones` | Name of display to mirror |
| `touchDevice` | Path to touch input device |
| `size` | Framebuffer size (DRM atomic) |
| `format` | Pixel format (DRM atomic) |

## References

- [Qt6 Embedded Linux Documentation](https://doc.qt.io/qt-6/embedded-linux.html)
- [EGLFS KMS Configuration](https://doc.qt.io/qt-6/embedded-linux.html#custom-configuration)

## License

MIT
