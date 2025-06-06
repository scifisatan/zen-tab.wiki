# 📦 Production Builds via GitHub Actions

## What Happens

- Builds the extension on git tag push
- Generates `.crx` for Chrome, `.xpi` for Firefox
- Auto-publishes GitHub Releases & changelog

## Secrets Used

| Secret              | Purpose                               |
|---------------------|---------------------------------------|
| `FIREFOX_API_KEY`   | Mozilla signing key                   |
| `FIREFOX_API_SECRET`| Mozilla signing auth                  |
| `CHROME_KEY_B64`    | Base64-encoded `.crx` signing key     |

> `key.pem` is injected at runtime. Never commit it.
