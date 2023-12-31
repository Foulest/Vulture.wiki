## Permissions
Vulture provides a range of commands to manage anti-cheat functionalities on your Minecraft server. Each command has an associated permission that grants users the ability to use that specific command. This guide details the permissions required for each Vulture command and their usage.

### Overview of Permissions
Understanding permissions is key to managing who has access to various Vulture commands on your server. Here’s a breakdown of the available permissions:

#### `vulture.main`
- **Permission for:** `/vulture`
- **Description:** Grants access to the main Vulture command. This command typically displays the help menu and basic plugin information.
- **Usage:** Recommended for administrators and staff who need an overview of Vulture's capabilities.
- **Default:** false

#### `vulture.alerts`
- **Permission for:** `/vulture alerts`
- **Description:** Allows users to toggle violation alerts on or off. It also controls who receives automated cheat detection alerts.
- **Usage:** Ideal for moderators and admins who need to monitor cheating incidents on the server.
- **Default:** false

#### `vulture.info`
- **Permission for:** `/vulture info <player>`
- **Description:** Grants the ability to access detailed information about a player’s interactions with the anti-cheat system.
- **Usage:** Useful for staff investigating specific players or reviewing their anti-cheat history.
- **Default:** false

#### `vulture.kick`
- **Permission for:** `/vulture kick <player> <reason>`
- **Description:** Allows users to silently kick a player from the server with a specified reason.
- **Usage:** Essential for moderators and admins who manage player behavior and enforce server rules.
- **Default:** false

#### `vulture.reload`
- **Permission for:** `/vulture reload`
- **Description:** Grants the ability to reload the Vulture configuration files without restarting the server.
- **Usage:** Should be restricted to higher-level staff, such as server administrators, who are responsible for making configuration changes.
- **Default:** false

#### `vulture.debug`
- **Permission for:** `/vulture debug`
- **Description:** Grants the ability to see Vulture's debug data in the console.
- **Usage:** Should be restricted to higher-level staff, such as server administrators, who want to view debug information related to checks.
- **Default:** false

### Assigning Permissions
To assign these permissions, use your server’s permission management system or plugin. Permissions can be granted to individual users or groups, depending on your server setup and requirements.

#### Example:
Using a permissions plugin, you might add a permission like so:

```
groups:
  admin:
    permissions:
      - vulture.main
      - vulture.alerts
      - vulture.info
      - vulture.kick
      - vulture.reload
      - vulture.debug
```

### Best Practices
- **Limit Access:** Only grant permissions to trusted staff members. Some commands can significantly impact gameplay and player experience.
- **Regular Audits:** Periodically review who has access to these permissions to maintain server security and integrity.

### Seeking Help
For assistance with permissions setup or general inquiries about Vulture permissions, feel free to open an issue in the [Issues section](https://github.com/Foulest/Vulture/issues) on GitHub.