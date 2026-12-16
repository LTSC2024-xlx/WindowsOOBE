# Windows Unattended Answer File

> Compatibility: **Windows 10 22H2 (amd64)** only. Other versions (other Win10 branches / Win11 / non-English builds) are not adapted - do not use.

A ready-to-use `unattend.xml` for Windows sysprep: skips the entire OOBE, sets an empty password for the built-in Administrator, auto-logs on once, and locks the time zone and regional settings.

## Usage

Run during system specialization (sysprep):

```
sysprep /generalize /oobe /shutdown /unattend:unattend-sysprep.xml
```

## Configuration

| Item | Value |
| --- | --- |
| Time zone | Pacific Standard Time (US Pacific) |
| Region / Language | en-US |
| Account | Built-in Administrator, empty password |
| Auto-logon | Enabled, `LogonCount=1` (first logon only) |
| OOBE | Skip EULA / local account / OEM registration / online account / wireless setup |
| Updates | `ProtectYourPC=3` (do not download updates automatically) |

### Time zone alternatives

Edit `<TimeZone>` in the XML to match your region:

| Region | Windows time zone ID |
| --- | --- |
| US Pacific | `Pacific Standard Time` (default) |
| US Eastern | `Eastern Standard Time` |
| United Kingdom | `GMT Standard Time` |

## Fixes over the common template

1. **Time zone**: localized display name replaced with a canonical Windows time zone ID; localized names may not be recognized by sysprep.
2. **Account**: `LocalAccount action="add"` replaced with `AdministratorPassword`. The built-in Administrator already exists, so `add` conflicts; `AdministratorPassword` also enables the built-in account.
3. **Namespaces**: added `wcm` / `xsi` declarations to match the Microsoft unattend schema.

## Security notice

Empty password + auto-logon is **only for offline testing or controlled intranets**. Do not use on internet-facing production machines. After the first desktop login, set a password immediately and change `AutoLogon.Enabled` to `false`.

## Validate XML syntax

```bash
python -c "import xml.etree.ElementTree as ET; ET.parse('unattend-sysprep.xml'); print('OK')"
```
