## Usage
Vulture is an advanced anti-cheat solution for Minecraft servers running on Spigot 1.8.8 or 1.8.9. This guide will help you understand how to use Vulture effectively on your server.

### Getting Started
After installing Vulture, familiarize yourself with its basic functions and features.

### Accessing Vulture Commands
Vulture provides several commands for managing its functionalities, accessible in-game or from the server console. Here are all of Vulture's commands:

- `/vulture`: Displays the main help menu.
- `/vulture alerts`: Toggles on/off violation alerts for administrators.
- `/vulture reload`: Reloads the configuration files for immediate changes.
- `/vulture debug`: Toggles on/off debug information in the console.
- `/vulture info <player>`: Shows detailed information about a specific player's interactions with Vulture.
- `/vulture kick <player> <reason>`: Allows for silently kicking a player with a reason not shown to other players.

*Note: Ensure you have the appropriate [permissions](https://github.com/Foulest/Vulture/wiki/Permissions) to use these commands.*

### Configuration File
Customize Vulture's behavior through the `settings.yml` file located in `plugins/Vulture`. Key configurable settings include:

- **Ban Message:** Customize the message displayed to players when someone is banned.
- **Blacklisted Payloads:** Add or remove client payloads from Vulture's detection database.
- **Control Over Checks:** Enable/disable specific checks, adjust violation thresholds, and set custom ban commands.

### Monitoring Cheat Detections
Vulture actively monitors and flags suspicious behavior. Admins receive alerts containing the player's name, the suspected cheat, and the violation level. To minimize false positives, adjust the detection sensitivity in `settings.yml`. Regular updates and community input contribute to Vulture's accuracy.

### Updates and Support
Stay updated with Vulture's latest versions on the [Releases page](https://github.com/Foulest/Vulture/releases). Regular updates ensure optimal performance and new features.

### Seeking Help
For support or bug reports, please open an issue in the [Issues section](https://github.com/Foulest/Vulture/issues) on GitHub. Your feedback is crucial for continual improvement.