# QEMU USB Precision Touchpad

A virtual USB Precision Touchpad for QEMU. The device uses the
built-in Windows Precision Touchpad driver to support native pinch
zoom and two-finger scrolling.

I originally developed this device for [virt-viewer-qt](https://github.com/Paladin-Tier-2/virt-viewer_qt).
Other frontends can use it through a TCP or Unix socket.

The device supports up to five simultaneous contacts. It cancels
active contacts when the frontend disconnects. Touchpad input requires no guest tool.

## Installation

The device currently targets QEMU 11.1.3 ( Subject to change )

```sh
python3 -m unittest discover -s tools -v
python3 tools/install_qemu_ptp.py /path/to/qemu
```

The tests verify the PTP protocol, HID descriptor and libvirt XML generation and the installation script generates the HID descriptor header, copies the device source files into QEMU and registers the device in Meson. Once compiled, QEMU exposes a virtual Precision Touchpad to Windows. This allows binarys like virt-viewer to translate physical trackpad gestures into native multitouch input.

```sh
qemu-system-x86_64 -device usb-ptp,help
```
Builds QEMU and verify that the new device is available:

## Usage

Add these arguments to QEMU. Adjust the USB bus to match your
configuration.

```sh
-chardev socket,id=ptp,host=127.0.0.1,port=47293,server=on,wait=off,nodelay=on \
-device '{"driver":"usb-ptp","bus":"usb.0","chardev":"ptp"}'
```

For libvirt, use the XML preparation script:

```sh
python3 tools/prepare_native_ptp_xml.py original.xml native-ptp.xml
```

Review the file before applying it.

## Device properties

| Property | Default |
|---|---:|
| width-mm | 400 |
| height-mm | 300 |
| units-per-mm | 20 |
| poll-interval-ms | 4 |
| watchdog-ms | 400 |

## Frontend 

When a frontend connects, the device sends a 12-byte packet
containing its geometry. The frontend sends contact data in
36-byte frames.

See [PROTOCOL.md](PROTOCOL.md) for the packet layouts.

## Testing

I tested the device with Windows 10, the USB VID/PID is experimental.
The TCP socket trusts local clients. On shared hosts, use a Unix
socket with restricted permissions.

## License

GPL-2.0-or-later. See [LICENSE](LICENSE).
