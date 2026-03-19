# Player Features & Interfaces

ORS-HytaleFoundations goes beyond simple chat commands by utilizing a custom UI framework to provide players with interactive, visually appealing menus.

Below is a breakdown of the core player-facing features included out-of-the-box: the Mail System and the Player Reporting system.

## ✉️ The Mail System

The asynchronous mail system allows players to communicate reliably, even if their friends or server staff are currently offline. Instead of relying on easily missed chat messages, players use a dedicated graphical interface.

### Accessing the Inbox
Players can open their personal inbox at any time by typing `/mail` in the game chat.

1. Unread Notifications: If enabled in the config, players are automatically notified upon logging in if they have unread messages waiting for them.

2. Inbox Management: From the main UI, players can read incoming messages, view who sent them and when, and delete old messages to stay under their inbox limit.

### Using the SendMailPage
To compose a new message, players can type `/mail send <playername>`. This opens the custom `SendMailPage` UI.

1. Text Input: Players are presented with a clean text box to write their message (character limits are determined by the `config.yml`).

2. Offline Delivery: If the target player is not currently on the server, the message is securely stored in the database and delivered the moment they next log in.

(Tip for Wiki Setup: Add a screenshot or short GIF here showing the _`SendMailPage`_ opening in-game.)


## 🚩 Player Reporting
Keeping your server safe and rule-compliant is critical. The reporting system gives your players a streamlined, frustration-free way to alert your staff team to rule-breakers or severe bugs.

### Submitting a Ticket

If a player encounters an issue, they can type `/report <playername>` (or simply `/report` for a general server issue, if configured). This opens the custom `PlayerReportPage`.

1. Detailed Context: The UI prompts the user to select a reason for the report (e.g., Cheating, Harassment, Bug) and provides a text area to add specific details.

2. Automated Data: The system automatically captures the reporter's name, the reported player's name, and the timestamp, meaning players don't have to manually type out this information.

3. Spam Prevention: Once submitted, the player is subject to a configurable cooldown before they can open the UI again.

### What Happens Next?

Once a player clicks "Submit" on the `PlayerReportPage`:

The ticket is saved securely to the database.

If `notify-staff-in-game` is true, all currently online staff members receive a real-time chat alert.

If Discord integration is enabled, a web-hook instantly pings your designated staff channel.

(Tip for Wiki Setup: Add a screenshot here showing the `PlayerReportPage` and the dropdown categories.)