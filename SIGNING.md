# Signing

Release APKs are signed in CI ([`.github/workflows/build.yml`](.github/workflows/build.yml))
from the `SIGNING_KEY` secret (base64 of a PKCS12 keystore), using `KEY_STORE_PASSWORD`.
The key alias is auto-detected during the build.

## Current key (v2.2 onward)

| Field | Value |
|---|---|
| Keystore | `volumewidget-release.jks` (PKCS12) |
| Alias | `volumewidget` |
| Key | RSA 2048, ~27-year validity |
| Cert SHA-256 | `31:BF:17:1F:4D:1C:EB:82:00:74:FD:31:D2:BC:A0:E1:48:A1:9C:78:A0:A5:51:3F:38:16:82:0F:B6:68:AC:AA` |

Get the fingerprint:

```bash
keytool -list -v -keystore volumewidget-release.jks | grep "SHA256:"
```

## Key history

- **v2.2 →** new key, minted 2026-11 after the previous key's password was lost.
- **v1.0 – v2.1** old key (`CN=kayz`, SHA-256
  `F9:0F:D8:3A:F0:7F:24:1C:64:42:35:7C:8A:5C:75:D2:6B:4B:24:C6:65:80:60:F2:8C:6B:7F:DE:8E:E5:B2:B6`) —
  password lost, abandoned. Crossing this boundary requires a reinstall (see README).

## Where the secrets live

- **GitHub Actions secrets:** `SIGNING_KEY` (base64 keystore), `KEY_STORE_PASSWORD`, `KEY_PASSWORD`.
- **Password:** stored in a password manager — **never** committed here.
- **Offline backup:** keep the `.jks` + its base64 + the password somewhere safe and off this repo.

> ⚠️ On IzzyOnDroid, Obtainium, and direct GitHub installs, users run **this** signed APK,
> so every future update must use this key. Lose it and those users can never update again.
> Back it up before publishing anywhere.
