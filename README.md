# Live Desktop Info

A small always-on-top Tkinter widget that displays the current Windows hostname and local IPv4 address. It is designed for support desks, shared terminals and lab devices where the machine identity should remain visible without opening a command prompt.

## Run

```powershell
python live_desktop_info.py
```

Python 3 is required; all other modules used by the application are part of the standard library. The displayed address is obtained from the host's current network resolution and may not represent every installed network adapter.
