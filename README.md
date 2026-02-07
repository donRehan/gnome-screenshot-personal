# GNOME Screenshot - My Version

A modified version of gnome-screenshot adapted for DWM clipboard compatibility in Linux Mint.

## About

This is a fork of the original GNOME Screenshot tool that has been modified to work better with DWM window manager and Linux Mint setups by using `xclip` for clipboard operations instead of the GTK clipboard.

## Changes

- **Clipboard Enhancement**: Modified clipboard functionality to use `xclip` instead of GTK clipboard
- **DWM Compatibility**: Improved compatibility with DWM window manager
- **Linux Mint Support**: Better integration with Linux Mint desktop environments

## Dependencies

- GLib 2.36
- GTK+ 3.12
- X11
- `xclip` utility (required for clipboard functionality)

## Installation

1. Install dependencies:
   ```bash
   sudo apt install xclip libgtk-3-dev
   ```

2. Build from source:
   ```bash
   ./autogen.sh
   make
   sudo make install
   ```

## License

This program is licensed under the GNU General Public License v2.0. See the COPYING file for details.

## Credits

Based on gnome-screenshot by the GNOME Project. Modified by Alhussien Rehan <alhussienrehan@hotmail.com> for DWM clipboard compatibility.

## Original Project

This is a fork of: https://gitlab.gnome.org/Archive/gnome-screenshot

**NOTE**: The original project is unmaintained, but this fork is actively maintained for DWM compatibility.
