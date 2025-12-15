# Home Assistant Add-on: VS Code Server (Coder)

This add-on runs [code-server](https://github.com/coder/code-server), which
provides VS Code in your browser. It allows you to edit your Home Assistant
configuration files, automations, and scripts directly from your web browser.

## Installation

1. Click the Home Assistant My button below to open the add-on on your Home
   Assistant instance.

   [![Open this add-on in your Home Assistant instance.][addon-badge]][addon]

1. Click the "Install" button to install the add-on.
1. Set a password in the configuration (optional but recommended).
1. Start the add-on.
1. Click "OPEN WEB UI" to access VS Code in your browser.

## Configuration

**Note**: _Remember to restart the add-on when the configuration is changed._

Example add-on configuration:

```yaml
password: "your-secure-password"
log_level: info
```

### Option: `password`

The password to access VS Code Server. If not set, authentication is disabled.
It is **strongly recommended** to set a password for security.

### Option: `log_level`

The `log_level` option controls the level of log output by the addon and can
be changed to be more or less verbose, which might be useful when you are
dealing with an unknown issue. Possible values are:

- `trace`: Show every detail, like all called internal functions.
- `debug`: Shows detailed debug information.
- `info`: Normal (usually) interesting events.
- `warning`: Exceptional occurrences that are not errors.
- `error`: Runtime errors that do not require immediate action.
- `fatal`: Something went terribly wrong. Add-on becomes unusable.

## Features

- Full VS Code experience in your browser
- Access to Home Assistant configuration files
- Persistent settings and extensions
- SSH and Git support for version control
- Ingress support for secure access through Home Assistant

## Mapped Directories

The following directories are available within VS Code:

- `/homeassistant` - Your Home Assistant configuration directory
- `/share` - Shared data directory
- `/ssl` - SSL certificates (read-only)
- `/config` - Add-on specific configuration

## Installing Extensions

Extensions can be installed from the VS Code marketplace directly within the
web interface. All installed extensions are persisted and will survive add-on
restarts and updates.

## Known Issues and Limitations

- Some extensions that require native binaries may not work on all architectures.
- The terminal within VS Code runs inside the add-on container, not on your
  host system.

## Support

Got questions?

- Check the [GitHub Issues](https://github.com/coder/code-server/issues) for
  code-server specific issues.
- Join the [Home Assistant Community Forum](https://community.home-assistant.io/).

## License

MIT License

[addon-badge]: https://my.home-assistant.io/badges/supervisor_addon.svg
[addon]: https://my.home-assistant.io/redirect/supervisor_addon/?addon=local_coder
