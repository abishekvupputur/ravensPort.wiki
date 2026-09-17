# Settings and diagnostics

[![Settings tab](https://raw.githubusercontent.com/abishekvupputur/ravensPort/main/media/settingsScreen.png)](https://raw.githubusercontent.com/abishekvupputur/ravensPort/main/media/settingsScreen.png)

**Autostart** — Settings tab → **Start with Windows**. Writes an `HKCU\...\Run` entry pointing at
the current exe. Never set automatically.

**Credentials** — Connect (or **Get token**, for an app login, which opens no browser), Refresh,
Disconnect (clears the local token without revoking the grant at the provider), Test, Edit,
Delete. A colored dot and expiry time refresh every 15 seconds. The token buttons are hidden for
an API key, which has nothing to authorize and nothing to refresh; Disconnect is hidden for an app
login, which would simply mint another token on the next request. Test appears only once a test
endpoint is set.

[![Credentials tab](https://raw.githubusercontent.com/abishekvupputur/ravensPort/main/media/credentialsScreen.png)](https://raw.githubusercontent.com/abishekvupputur/ravensPort/main/media/credentialsScreen.png)

---
