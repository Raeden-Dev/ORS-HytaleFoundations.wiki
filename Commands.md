# Commands Reference
Below is a complete list of all commands included in ORS-HytaleFoundations, along with their required permission nodes.

Note: All commands can be executed in-game. Arguments wrapped in < > are required, while arguments in [ ] are optional.


### ✉️ Mail System Commands

These commands allow players to interact with the async mail system and the custom UI.

| Command | Usage | Description | Permission Node |
| :--- | :--- | :---| :--- |
| `/mail` | `/mail` | Opens the main Mail Inbox UI. | `ors.mail.use` |
| `/mail send` | `/mail send <player>` | Opens the `SendMailPage` addressed to a specific player. | `ors.mail.send` |
| `/mail clear` | `/mail clear` | Deletes all read messages from the player's inbox. | `ors.mail.use` |


### 🚩 Player Report Commands

Commands for players to report issues, and for staff to manage those tickets.

| Command | Usage | Description | Permission Node |
| :--- | :--- | :---| :--- |
| `/report` | `/report <player>` | Opens the `PlayerReportPage` to file a detailed report against a user. | `ors.report.use` |
| `/reports` | `/reports` | (Staff) Opens the moderation UI to view and manage active tickets. | `ors.staff.reports` |
| `/reports claim` | `/reports claim <id>` | (Staff) Assigns a specific report ticket to the executing staff member. | `ors.staff.reports` |


### ⚙️ Administration Commands
Core commands for managing the plugin itself.

| Command | Usage | Description | Permission Node |
| :--- | :--- | :---| :--- |
| `/ors` | `/ors` | Displays the plugin version and basic info. | _None_ |
| `/ors help` | `/ors help` | Displays a list of available admin commands. | `ors.admin.help` |
| `/ors reload` | `/ors reload` | Reloads the config.yml and refreshes the database connection without restarting the server. | `ors.admin.reload` |
