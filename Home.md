# Alt Checker Bot Wiki

## Table of Contents
- [Overview](#overview)
- [Usage](#usage)
- [Commands](#commands)
  - [/altcheck](#altcheck-username)
  - [/requestchange](#requestchange-username-render_type)
  - [/suggest](#suggest-suggestion)
  - [/setrender](#setrender-username-render_type)
- [Output](#output)
- [Errors](#errors)
- [Contact](#contact)
- [Terms of Service](#terms-of-service)
- [Privacy Policy](#privacy-policy)

## Overview
Alt Checker Bot is a Discord bot that helps identify alternate accounts in Minecraft by using UUIDs and providing information about FKDR (Final Kill/Death Ratio) and related statistics.

## Usage
You can add Alt Checker to your Discord server [here](https://discord.com/oauth2/authorize?client_id=1350950336688422983).

## Commands
### /altcheck <username>
Checks for alternate accounts associated with the given Minecraft username and provides relevant stats.

### /requestchange <username> <render_type>
Request a skin render change from [Lunar Eclipse Studio](https://docs.lunareclipse.studio/). The render_type must match one of the following:
- default, marching, walking, crouching, crossed, criss_cross, ultimate, isometric, head, custom, cheering, relaxing, trudging, cowering, pointing, lunging, dungeons, facepalm, sleeping, dead, archer, kicking, mojavatar, reading, high_ground, clown

### /suggest <suggestion>
Suggest features or improvements for the bot to the developers.

### /setrender <username> <render_type> (Dev Only)
Changes a user's skin render type. The render_type must be one of the allowed types listed under /requestchange.

## Output
![](https://cdn.discordapp.com/attachments/1351712600102273091/1352075807090278432/image.png?ex=67dcb238&is=67db60b8&hm=2651adef66498b18bfd51eadee116e84a8f64a34af6fd52558b5a01b9caf30b8&)

## Errors
Here are some common errors you may encounter when using the Alt Checker Bot:

- **"N/A FKDR"**: This error indicates a problem with retrieving the FKDR (Final Kill/Death Ratio) for the requested account. This usually happens due to an issue with the API request. Error code **429** is returned, meaning there have been too many requests made in a short amount of time. You can try again later to resolve this issue.

If you encounter any other errors, please refer to the [Contact](#contact) section for support.

## Contact
For any questions, feedback, or support, please contact the bot developers.

[Discord](https://discord.com/users/569334038326804490)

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