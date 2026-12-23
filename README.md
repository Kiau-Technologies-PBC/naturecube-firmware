# natureCube firmware

Compiled firmware releases for natureCube devices (ESP32-S3 based). natureCubes
check this repository's latest release once a day and install newer firmware
over wifi. The source code is not published here.

Each release holds two channels:

| File | For |
| --- | --- |
| `naturecube.bin` / `.txt` | cubes that sleep between updates |
| `naturecube-demo.bin` / `.txt` | display cubes that stay awake |

The `.txt` file is one line: `<version> <size in bytes> <sha256>`. A cube only
installs a release whose version is higher than its own and whose download
matches the size and checksum. If the new firmware cannot fetch a picture,
the cube returns to the previous version.

## License

Copyright © 2026 Kiau Technologies PBC. All rights reserved.

You may download these files and install them on natureCube devices. No other
rights are granted. See [THIRD_PARTY.md](THIRD_PARTY.md) for components that
carry their own licenses.
