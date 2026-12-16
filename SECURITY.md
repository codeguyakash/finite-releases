# Security Policy

## Architecture & Offline Guarantee

Finite is a native macOS application and WidgetKit extension designed to operate **100% offline**:

- Zero network requests or background daemons
- No accounts, tokens, or cloud sync
- Preferences are stored strictly on your Mac in local `UserDefaults` (`group.com.codeguyakash.Finite`)

## Verifying Downloads

Every release on [codeguyakash/finite-releases](https://github.com/codeguyakash/finite-releases/releases) includes a `Finite.dmg.sha256` checksum file. Verify your download before opening:

```bash
shasum -a 256 -c Finite.dmg.sha256
```

## Reporting a Vulnerability

If you discover a security issue in Finite or its website, please report it privately instead of opening a public issue:

- **Email**: [finite@codeguyakash.in](mailto:finite@codeguyakash.in)
- **Expected response**: Within 48 hours

Please include steps to reproduce, your macOS version, and the Finite release version (e.g. `v1.0.1`).
