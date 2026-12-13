# Security Policy

## Supported versions

Security reports are welcome for the current default branch.

## Reporting a vulnerability

Please use GitHub's **Report a vulnerability** option in the repository's Security tab to submit a private report. Avoid opening a public issue for credentials, exploitable bugs, or personal data.

Include the affected component, impact, reproducible steps, and any suggested mitigation. Do not include live bot tokens or other secrets in the report.

## Secret handling

- Keep Telegram bot tokens, webhook secrets, and dashboard passwords in environment variables or a platform secret manager.
- Never commit .env files or credentials.
- If a token is exposed, revoke it immediately through @BotFather and create a replacement.
- Removing a secret from the latest source file does not erase it from Git history. History cleanup may be needed after the credential has been revoked.
