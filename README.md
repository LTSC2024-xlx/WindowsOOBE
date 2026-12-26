# Windows Unattended Answer File

> Compatibility: **Windows 10 22H2 (amd64)** only. Other versions (other Win10 branches / Win11) are not adapted - do not use.

Ready-to-use `unattend.xml` files for Windows sysprep: skip the entire OOBE, set an empty password for the built-in Administrator, auto-log on once, and lock the time zone and regional settings.

## Variants

| File | Region / Language | Time zone |
| --- | --- | --- |
| `unattend-sysprep.xml` | en-US (US English) | `Pacific Standard Time` (US Pacific, default) |
| `unattend-sysprep-uk.xml` | en-GB (UK English) | `GMT Standard Time` (United Kingdom) |
| `unattend-sysprep-cn.xml` | zh-CN (Simplified Chinese) | `China Standard Time` (China Standard) |
| `unattend-sysprep-in.xml` | en-IN (Indian English) | `India Standard Time` (India, UTC+5:30) |

All four share the same behavior - only the language and time zone differ. Pick the file matching your target region and rename it to `unattend.xml` when deploying.

### Other time zones

To target another region, edit `<TimeZone>` in the chosen file:

| Region | Windows time zone ID |
| --- | --- |
| US Pacific | `Pacific Standard Time` |
| US Eastern | `Eastern Standard Time` |
| United Kingdom | `GMT Standard Time` |
| China Standard | `China Standard Time` |
| India | `India Standard Time` |

## Usage

Run during system specialization (sysprep):

```
sysprep /generalize /oobe /shutdown /unattend:unattend.xml
```

## Configuration (shared)

| Item | Value |
| --- | --- |
| Account | Built-in Administrator, empty password |
| Auto-logon | Enabled, `LogonCount=1` (first logon only) |
| OOBE | Skip EULA / local account / OEM registration / online account / wireless setup |
| Updates | `ProtectYourPC=3` (do not download updates automatically) |

## Fixes over the common template

1. **Time zone**: localized display name replaced with a canonical Windows time zone ID; localized names may not be recognized by sysprep.
2. **Account**: `LocalAccount action="add"` replaced with `AdministratorPassword`. The `add` action creates a *new* account, so it is not the documented way to configure the existing built-in Administrator. The built-in account is enabled by `AutoLogon`, not by `AdministratorPassword`. The old `add` form still installs on Windows 10 22H2 (19041), but behavior on other versions is not guaranteed.
3. **Namespaces**: added `wcm` / `xsi` declarations to match the Microsoft unattend schema.

## Security notice

Empty password + auto-logon is **only for offline testing or controlled intranets**. Do not use on internet-facing production machines. After the first desktop login, set a password immediately and change `AutoLogon.Enabled` to `false`.

## Validate XML syntax

```bash
python -c "import xml.etree.ElementTree as ET; [ET.parse(f) for f in ['unattend-sysprep.xml','unattend-sysprep-uk.xml','unattend-sysprep-cn.xml','unattend-sysprep-in.xml']]; print('OK')"
```
