# ORS-HytaleFoundations

Welcome to the official wiki for ORS-HytaleFoundations, which is a core utility plugin and custom UI framework designed to power essential features on  Hytale server.
Built with both server administrators and developers in mind, this plugin provides out-of-the-box, ready-to-use systems while simultaneously acting as a robust foundation for other plugins to build upon. Instead of starting from scratch, ORS-HytaleFoundations handles the heavy lifting for common server needs and custom user interfaces.

Author: Raeden-Dev

Mod URL: [https://github.com/Raeden-Dev/ORS-HytaleFoundations](https://github.com/Raeden-Dev/ORS-HytaleFoundations)

Wiki URL: [https://github.com/Raeden-Dev/ORS-HytaleFoundations/wiki](https://github.com/Raeden-Dev/ORS-HytaleFoundations/wiki)


## Key Concepts
1. [Getting Started](https://github.com/Raeden-Dev/ORS-HytaleFoundations/wiki/getting started)
2. [Commands](https://github.com/Raeden-Dev/ORS-HytaleFoundations/wiki/commands)
2. [Player Features & Interfaces]
3. [Administrator Guide]
4. [Developer API & Framework]


## Features Overview
ORS-HytaleFoundations is more than just a drag-and-drop plugin; it is a comprehensive Java-based framework designed to enhance the player experience while giving developers the tools they need to build custom interfaces rapidly.


### 🖥️ Custom UI Framework
At the core of the project is a robust, lightweight system for rendering custom user interfaces directly within the Hytale client.

1. Component-Based Rendering: Easily map and display custom UI elements on the player's screen without wrestling with raw packet data.

2. State Management: The framework handles the logic of opening, updating, and closing interfaces seamlessly.

3. Scalable Architecture: Designed from the ground up to let you add new UI pages with minimal boilerplate code.


### ✉️ Interactive Mail System
A fully functional, asynchronous messaging system that allows players to communicate even when they aren't online at the same time.

1. `SendMailPage` Interface: A sleek, custom in-game menu where players can compose and address their messages.

2. Offline Delivery: Messages are safely stored and delivered the moment the recipient logs back into the server.

3. Inbox Management: Players can easily read, archive, or delete their received mail through the built-in interface.


### 🚩 Comprehensive Player Reporting
Give your moderation team the tools they need to keep your server safe with a streamlined reporting pipeline.

1. `PlayerReportPage` Interface: A dedicated, easy-to-use menu where players can submit detailed reports about rule-breakers or bugs.

2. Automated Data Capture: Automatically logs the reporter, the reported player, and the context of the situation.

3. Staff Management Tools: Secure commands and interfaces for server staff to review, claim, and resolve incoming tickets.


### 🛠️ Developer-Friendly API
Built by a developer, for developers. ORS-HytaleFoundations exposes a clean API so you can leverage its systems in your own plugins.

1. Easy Integration: Hook into the UI framework to register and display your own custom pages alongside the built-in ones.

2. Custom Event Hooks: Listen for specific actions, such as when a piece of mail is sent or a report is filed, to trigger your own custom code.

3. Modular Design: Extend the base classes to create entirely new features using the underlying foundation.


### ⚙️ Plug-and-Play Administration
For server owners who just want the features without writing any code, everything works right out of the box.

1. Fully Configurable: Tweak limits, cooldowns, and storage options via standard configuration files.

2. Granular Permissions: Total control over who can send mail, submit reports, and access staff-only commands using a standard permission node system.


### 📥 Installation
1. Download the Plugin: Navigate to the [Releases](https://www.google.com/search?q=https://github.com/Raeden-Dev/ORS-HytaleFoundations/releases) page on GitHub and download the latest version of the `.jar` file. 

2. Stop Your Server: Always ensure your Hytale server is fully stopped before installing or updating core plugins to prevent data corruption.

3. Install the File: Move the downloaded `ORS-HytaleFoundations.jar` file into your server's `plugins` (or `mods`) directory.

4. Start the Server: Boot up your server. The plugin will automatically load, generate its necessary storage folders, and create the default `config.yml` file.

Verify: Check your server console for the startup message confirming that ORS-HytaleFoundations and its UI frameworks have successfully initialized.


### ⚙️ Configuration
Once the plugin has run for the first time, you will find a `config.yml` file located in `plugins/ORS-HytaleFoundations/`. You can edit this file using any standard text editor (like VS Code or Notepad++) to tweak the plugin's behavior.
Configuration Breakdown

1. Database Settings: By default, the plugin uses SQLite, which requires zero setup and stores data securely in the plugin's folder. If you are running a large network and want to sync data across servers, switch the `type` to `mysql` and fill in your database credentials.

2. Mail System: You can completely toggle the `SendMailPage` and inbox system on or off. Adjust `max-inbox-size` to prevent database bloat, and ensure `notify-on-join` is set to `true` so players don't miss important messages.

3. Player Reports: If you use a different moderation tool, you can disable this feature. The `report-cooldown` is highly recommended to prevent players from spamming the `PlayerReportPage` and overwhelming your staff.

Note: After making any changes to the `config.yml` file, you must either restart your server or run the plugin's reload command (if enabled) for the changes to take effect.


### 📋 Requirements

To run or develop with ORS-HytaleFoundations, you will need:

1. Java 17 or higher.

2. A compatible **Hytale server/mod-loader**.

3. Database: SQLite (works automatically out-of-the-box) or MySQL (if you want to sync data across multiple servers).


🤝 Support & Community
If you run into issues, have questions, or want to suggest a new feature for the UI framework or core systems, there are several ways to get help:

1. GitHub Issues: If you have found a bug, received an error in your console, or want to request a new feature, please open a ticket on our [GitHub Issues page](https://www.google.com/search?q=https://github.com/Raeden-Dev/ORS-HytaleFoundations/issues). Be sure to include your server version, plugin version, and any relevant error logs.

2. Documentation: Before reaching out, please check the rest of this Wiki! The answer to most configuration and API questions can be found in the documentation.

3. Community Discord: Join our Discord server (Add your Discord invite link here) to chat with other server owners and developers, get real-time help, and show off the custom UIs you've built using the framework.

📄 License
This project is licensed under the MIT License.

This means you are free to use, modify, distribute, and even use this framework in commercial server environments, provided that the original copyright and license notice are included in any copies or substantial portions of the software.

For the full legal text, please review the [`LICENSE`](https://www.google.com/search?q=%5Bhttps://github.com/Raeden-Dev/ORS-HytaleFoundations/blob/main/LICENSE%5D(https://github.com/Raeden-Dev/ORS-HytaleFoundations/blob/main/LICENSE)) file located in the root of the repository.