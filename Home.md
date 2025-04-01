# Alt Checker Bot Wiki

## Table of Contents
- [Overview](#overview)
- [Usage](#usage)
- [Commands](#commands)
  - [Alt Detection & Stats](#-alt-detection--stats)
    - [/altcheck](#altcheck-)
    - [/bedwars](#bedwars-)
    - [/leaderboard](#leaderboard-timeframe-mode)
  - [Render Settings](#-render-settings)
    - [/setrender](#setrender-username-render_type-admin-only)
    - [/requestchange](#requestchange-username-render_type)
  - [Server Management](#-server-management)
    - [/announce](#announce-channel-title-message-admin-only)
    - [/poll](#poll-question-option1-option2-option3-option4)
    - [/clear](#clear-amount-channel-mod-only)
  - [Community](#-community)
    - [/suggest](#suggest-suggestion)
    - [/discord](#discord)
  - [Utility](#-utility)
    - [/ping](#ping)
    - [/help](#help-command)
    - [/info](#info)
- [Output](#output)
- [Errors](#errors)
- [Contact](#contact)
- [Credits](#credits)
- [Terms of Service](#terms-of-service)
- [Privacy Policy](#privacy-policy)

## Overview
Alt Checker Bot is a powerful Minecraft utility bot featuring Bedwars statistics, alt detection, and server management tools. The bot leverages multiple APIs to provide comprehensive player information and statistics.

**Key Features:**
• Alt Detection System
• Bedwars Statistics & Leaderboards
• Server Management Tools
• Community Features

## Usage
You can add Alt Checker to your Discord server [here](https://discord.com/oauth2/authorize?client_id=1350950336688422983).

## Commands

## Commands

### 🔍 Alt Detection & Stats
#### /altcheck <username>
Checks for alternate accounts associated with the given Minecraft username and provides:
- UUID and NameMC profile link
- FKDR (Final Kill/Death Ratio)
- Urchin Tags for cheat detection
- Similar usernames with change dates
- List of potential alt accounts with their FKDR and tags

#### /bedwars <username>
Displays detailed Bedwars statistics including:
- Win/Loss ratio and counts
- Final K/D ratio and counts
- Bed Break/Loss ratio and counts
- Regular K/D ratio and counts
- Star level

#### /leaderboard [timeframe] [mode]
View Bedwars leaderboard statistics
- Timeframe options: Daily, Weekly, Lifetime
- Mode options: Beds, Final Kills, Wins
- Displays visual leaderboard with player rankings

### ⚙️ Render Settings
#### /setrender <username> <render_type> (Admin Only)
Set a player's skin render type. See [Lunar Eclipse Studio](https://docs.lunareclipse.studio/) for available render types.

#### /requestchange <username> <render_type>
Request a change to your player model rendering. See [Lunar Eclipse Studio](https://docs.lunareclipse.studio/) for available render types.

### 🖥️ Server Management
#### /announce <channel> <title> <message> (Admin Only)
Create formatted announcements in specified channels with:
- Custom title and message
- Embedded format with footer attribution
- Administrator permission required

#### /poll <question> <option1> <option2> [option3] [option4]
Create interactive polls with:
- Custom question
- 2-4 options
- Automatic reaction options
- Results tracking

#### /clear <amount> [channel] (Mod Only)
Clear messages in a channel:
- Delete 1-100 messages
- Optional channel specification
- Requires manage messages permission

### 👥 Community
#### /suggest <suggestion>
Submit suggestions for the bot:
- Suggestions are sent to a dedicated channel
- Includes user attribution and origin
- Tracked for review

#### /discord
Get an invite link to the official Discord server:
- Interactive button for instant join
- Embedded format with server information

### 🛠️ Utility
#### /ping
Check the bot's latency:
- Shows response time in milliseconds
- Connection status verification

#### /help [command]
Display help information:
- List all available commands by category
- Detailed information for specific commands
- Usage examples and parameter descriptions

#### /info
View bot statistics and information:
- Server count and uptime
- Command count and version
- System performance metrics

## Output
![](https://cdn.discordapp.com/attachments/1352113540843966494/1352113553443782718/image.png?ex=67dcd560&is=67bb83e0&hm=cbb180354250432bc7c22b7ef6c2460f19a31fcdc5548f986f3de22cf2ef79a8&)

## Errors
Here are some common errors you may encounter when using the Alt Checker Bot:

- **"N/A FKDR"**: This error indicates a problem with retrieving the FKDR (Final Kill/Death Ratio) for the requested account. This usually happens due to an issue with the API request. Error code **429** is returned, meaning there have been too many requests made in a short amount of time. You can try again later to resolve this issue.

If you encounter any other errors, please refer to the [Contact](#contact) section for support.

## Contact
For any questions, feedback, or support, please contact the bot developers.

[Discord](https://discord.com/users/569334038326804490)

## Credits
Alt Checker Bot is powered by several powerful APIs:

- [Polsu API](https://polsu.xyz/) - The most advanced Minecraft API, providing alt detection and Bedwars statistics
- [BWStats](https://bwstats.shivam.pro/) - Providing detailed Bedwars statistics and FKDR calculations
- [Urchin](https://urchin.ws/) - Providing player verification and cheat detection data
- [Lunar Eclipse Studio](https://docs.lunareclipse.studio/) - Providing high-quality Minecraft skin renders

---

## Terms of Service

By using the Alt Checker Bot, you agree to the following Terms of Service:

1. **Usage**: You may use the bot for personal, non-commercial purposes only. You are prohibited from using the bot for any unlawful activities or activities that may violate these terms.

2. **Data Collection**: The bot may collect and store user data, including Minecraft usernames, UUIDs, and related statistics. This information is used solely for the bot's functionality and will not be shared with third parties, except when required by law.

3. **Bot Availability**: We make no guarantees regarding the bot’s uptime or availability. We reserve the right to modify or suspend the bot at any time, without prior notice.

4. **Modifications**: The bot developers may modify, update, or remove features of the bot at any time without prior notice.

5. **Account Responsibility**: Users are solely responsible for their actions while using the bot. Any abuse or violation of these terms may result in being banned from using the bot.

6. **No Warranty**: The bot is provided "as is" without any warranties, express or implied. We do not guarantee the accuracy, reliability, or availability of the bot.

7. **Changes to the Terms**: We may update these Terms of Service at any time. All changes will be posted here, and continued use of the bot constitutes acceptance of the updated terms.

---

## Privacy Policy

Alt Checker Bot respects your privacy and is committed to protecting your personal information. This Privacy Policy explains how we collect, use, and protect your data.

1. **Information We Collect**:
   - Minecraft usernames and UUIDs.
   - Skin render data requested by users.

2. **How We Use Your Information**:
   - To provide the primary functionality of the bot (identifying alternate accounts and providing relevant stats).
   - To process requests for skin renders and feature suggestions.
   - To improve the bot’s performance and functionality based on user feedback.

3. **Data Sharing**:
   - We do not share your personal data with third parties except when required by law or for the purpose of processing skin renders through [Lunar Eclipse Studio](https://docs.lunareclipse.studio/).

4. **Data Security**:
   - We take reasonable precautions to protect your data but cannot guarantee its absolute security.

5. **Your Rights**:
   - You have the right to request access to your data, request corrections, or request deletion of your personal information.

6. **Changes to the Privacy Policy**:
   - We may update this Privacy Policy from time to time. All updates will be posted here. Please review it periodically to stay informed about how we are protecting your data.

---