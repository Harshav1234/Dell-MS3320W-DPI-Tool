**Dell MS3320W DPI Tool for Debian Linux**

A Tkinter GUI for setting and checking DPI on a Dell MS3320W wireless mouse through its Dell Universal Receiver.

**Supported configuration**

- Mouse: Dell MS3320W
- USB receiver vendor ID: `0x413C`
- USB receiver product ID: `0x4503`
- Firmware reported as working by the project: `0.2.4.0` and `0.2.4.4` (not independently verified)
- DPI presets: 1000, 1600, 2400, 4000 DPI
- HID feature report: 32 bytes, report ID `0x08`

***Warning:*** *These HID commands are device-specific. Use only with the intended receiver and firmware. A successful USB detection does not guarantee that the receiver accepts DPI commands.*

**1. Install prerequisites**

On Debian or Ubuntu:

```
sudo apt update
 sudo apt install python3 python3-tk python3-hid libhidapi-hidraw0 libhidapi-libusb0 usbutils udev acl
 
```

Install the HID Python bindings using Debian's system package manager. No virtual environment or `pip` is required:

```
python3 -c 'import tkinter; import hid; print("Tkinter and HID ready")'
 
```

If `import hid` fails, confirm that `python3-hid` is available on your Debian release:

```
apt-cache policy python3-hid
 
```

Use the system `/usr/bin/python3` interpreter so Debian-installed packages are visible. Do not use `sudo pip install` or `--break-system-packages`.

**2. Connect and identify the receiver**

Plug in the Dell USB receiver and check:

```
lsusb -d 413c:4503
 ls -l /dev/hidraw*
 
```

The GUI may report multiple HID interfaces for the same receiver. This is normal. The example error below indicates that enumeration worked but opening each interface failed:

```
interface=0: OSError: open failed
 interface=1: OSError: open failed
 interface=2: OSError: open failed
 
```

To inspect HID properties:

```
for dev in /sys/class/hidraw/hidraw*; do
     echo "Device: /dev/${dev##*/}"
     udevadm info -q property -p "$dev" | grep -E 'HID_ID|ID_VENDOR_ID|ID_MODEL_ID' || true
 done
 
```

Find the node(s) associated with `413c:4503`; do not assume a fixed `hidraw` number.

**3. Configure access permissions (recommended)**

Create a narrowly scoped udev rule:

```
sudo nano /etc/udev/rules.d/99-dell-ms3320w.rules
 
```

Add this line:

```
SUBSYSTEM=="hidraw", ATTRS{idVendor}=="413c", ATTRS{idProduct}=="4503", TAG+="uaccess"
 
```

Reload the rules:

```
sudo udevadm control --reload-rules
 sudo udevadm trigger --subsystem-match=hidraw
 
```

Unplug and reconnect the receiver. If necessary, log out and back in to your graphical desktop session.

`TAG+="uaccess"` relies on desktop-session ACL support. It may not grant access in headless, remote, or differently configured sessions. Check the relevant node (replace `hidrawX`):

```
ls -l /dev/hidrawX
 getfacl /dev/hidrawX
 
```

Avoid making all HID devices world-writable (for example, `chmod 666 /dev/hidraw*`).

**4. Test opening the HID interfaces**

Create `test_hid.py` next to the GUI script:

```
import hid
 
 VID = 0x413C
 PID = 0x4503
 
 items = hid.enumerate(VID, PID)
 print(f"Matching HID collections: {len(items)}")
 
 for item in items:
     path = item.get("path")
     print("Interface:", item.get("interface_number"))
     print("Path:", path)
     if not path:
         continue
 
     device = hid.device()
     try:
         device.open_path(path)
         print("SUCCESS: HID interface opened")
     except OSError as exc:
         print("FAILED:", repr(exc))
     finally:
         device.close()
 
```

Run it directly with the system Python interpreter:

```
/usr/bin/python3 test_hid.py
 
```

If every interface fails, perform **one diagnostic test** as root using the same virtual-environment interpreter:

```
sudo /usr/bin/python3 test_hid.py
 
```

Interpret the results:

|  |  |
| - | - |
| **Result** | **Likely next step** |
| Opens as normal user | Launch the GUI and test DPI readback. |
| Opens only as root | Fix udev rules, ACLs, and session access. |
| Fails even as root | Investigate device paths, HID backend, device state, and driver conflicts. |
| No matching collections | Check USB connection and VID/PID with `lsusb`. |

 

Do not routinely run the GUI as root.

**5. Launch the GUI**

Run your existing Python file directly (replace the filename with its actual name):

```
User$sudo python3 dell_hid_gui_Debian_Linux.py
 
```

In the GUI:

1. Click **Refresh devices** to detect the receiver.
2. Review the displayed USB bus and port path.
3. Check the automatically detected DPI, if standalone `GET_REPORT` is supported.
4. Select **1000**, **1600**, **2400**, or **4000 DPI**.
5. Click **Load preset** to preview the report; this does **not** change the mouse DPI.
6. Click **Apply DPI** to send the report and read back the result.
7. Review **Response and verification** and **Activity log**.

The GUI sends these four-byte prefixes followed by 28 zero bytes:

|  |  |
| - | - |
| **DPI** | **Report prefix** |
| 1000 | `08 11 01 01` |
| 1600 | `08 11 01 02` |
| 2400 | `08 11 01 03` |
| 4000 | `08 11 01 04` |

 

A readback matching the expected bytes is useful evidence but does not independently measure physical mouse DPI.

**6. Troubleshooting**

`OSError: open failed` **on every interface**

1. Confirm `lsusb -d 413c:4503` lists the receiver.
2. Inspect `/dev/hidraw*` permissions and the receiver's ACL with `getfacl`.
3. Install the udev rule above and reconnect the receiver.
4. Run `test_hid.py` as your user, then once as root for diagnosis.
5. If root also fails, check whether the HID path reported by `hid.enumerate()` exists, whether the receiver was disconnected, and whether another program is interfering.

**Permission denied**

Confirm the udev rule is spelled correctly and the receiver was replugged. For a matching `hidraw` node, inspect:

```
udevadm info -a -n /dev/hidrawX
 getfacl /dev/hidrawX
 
```

**Receiver detected but current DPI unavailable**

The receiver may not expose a meaningful standalone `GET_REPORT` before a DPI command. This does not by itself prove the DPI write is broken.

`SET_REPORT` **works but verification fails**

Check the report ID, firmware, chosen HID interface, readback length, and returned DPI code. Do not report the DPI as confirmed unless the returned code matches the requested preset and the expected report structure.

**Python says** `No module named hid`

Install the Debian package and verify the system interpreter:

```
sudo apt install python3-hid
 /usr/bin/python3 -c 'import hid; print(hid.__file__)'
 
```

**Tkinter fails to start**

Make sure `python3-tk` is installed and launch from a graphical desktop session with a working display server.

**7. Optional GUI diagnostic improvement**

In your GUI's `operation_worker`, replace:

```
device.open_path(item["path"])
 
```

with:

```
try:
     device.open_path(item["path"])
 except OSError as exc:
     raw_path = item["path"]
     path = raw_path.decode("utf-8", errors="replace") if isinstance(raw_path, bytes) else str(raw_path)
     if path.startswith("/dev/hidraw"):
         accessible = os.access(path, os.R_OK | os.W_OK)
         raise OSError(
             f"Cannot open HID device: {path}; "
             f"read/write permission: {accessible}; original error: {exc}"
         ) from exc
     raise OSError(f"Cannot open HID device: {path}; original error: {exc}") from exc
 
```

The existing GUI already imports `os`. `os.access` is only a diagnostic hint; it cannot establish the exact reason that HIDAPI failed.

**8. Collect information for further debugging**

If the problem remains, collect:

```
lsusb -d 413c:4503
 ls -l /dev/hidraw*
 /usr/bin/python3 test_hid.py
 sudo /usr/bin/python3 test_hid.py
 
```

Also record your Debian version, firmware version if known, and the receiver's relevant `getfacl` output. Share the error messages, but avoid sharing unrelated system identifiers.
