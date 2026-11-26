# An Otter Wiki for TOS 7

An Otter Wiki edits Markdown pages and records revisions in a local Git repository. The package uses the upstream 2.27.0 slim image for x86_64 and aarch64.

Open the application in App Center or visit `http://NAS:19159` on a trusted LAN. Register your first account to become the administrator. Register before allowing other people to reach the port. The shipped settings require an approved account to read, edit or attach files. Use the settings page to approve further accounts or restrict registration.

The main service runs as UID and GID 33. Its `/app-data` mount contains the Git repository, settings and account database. Back up the complete mount before upgrading or uninstalling. Removing a visible page does not remove its history. Use a TLS reverse proxy for access over untrusted networks.

[Privacy policy](PRIVACY.md) · [Upstream project and license](https://github.com/redimp/otterwiki)
