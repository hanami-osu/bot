# Privacy Policy

## 1. Introduction

Welcome to Hanami. This privacy policy explains how we collect, use, and protect your personal information when you use our Discord bot.

## 2. Information We Collect

Hanami collects and stores the following information:

- Discord user IDs and user preferences (e.g., preferred game modes, embed styles)
- Server IDs, server names, server owner IDs, and bot join dates
- Server custom command prefixes
- Command usage statistics and execution logs (including user IDs, usernames, server IDs, server names, and commands executed)
- osu! user IDs (when linked by users)
- osu! user scores, including detailed play statistics
- Cached osu! beatmap data

## 3. How We Use Your Information

We use the collected information for the following purposes:

- To provide and maintain bot functionality
- To customize bot responses based on user and server preferences
- To improve user experience and debug issues using execution logs
- To track command usage and optimize performance
- To link Discord accounts with osu! accounts for related features
- To cache beatmap data to reduce API requests and improve response times

## 4. Data Storage and Security

All data is stored securely in our database (MariaDB) and in-memory datastores (Redis). We implement appropriate technical and organizational measures to protect your personal information against unauthorized access, alteration, disclosure, or destruction. Error and command execution logs are stored locally, and runtime error reports (which may include message contents that triggered the error) are sent to a private developer Discord channel to facilitate rapid debugging and issue resolution.

## 5. Third-Party Services

Hanami integrates with the osu! API. Please refer to the [osu! Privacy Policy](https://osu.ppy.sh/legal/en/Privacy) for information on how they handle your data.

## 6. Your Rights

You have the right to:

- Access the personal information we hold about you
- Request correction of your personal information
- Request deletion of your data from our systems

### Deleting Bot data yourself

Sign in at [hanami.yorunoken.com](https://hanami.yorunoken.com) with the same Discord account, open account privacy, and delete your Hanami account. This immediately removes your Hanami website account together with your Bot user row (keyed to your Discord ID, including your linked osu! ID and saved preferences). The bot stops recognising you until you link again.

To stop the bot using your osu! account without deleting anything else, run `/unlink`.

Deletion requires a recent Discord sign-in and a typed confirmation. It does not remove cached osu! scores and beatmap data, which are tied to osu! IDs rather than to your Discord account; email privacy@yorunoken.com to request their removal. Scores may be cached again if someone later runs a command against the same osu! profile. Server records (server IDs, names, owner IDs, prefixes) belong to the server rather than to you and are removed when the bot leaves the server.

## 7. Changes to This Policy

We may update this privacy policy from time to time. We will notify users of any significant changes through our support server.

## 8. Contact Us

If you have any questions about this privacy policy or want to make a privacy request, email privacy@yorunoken.com. The support server is for general help, not for privacy requests.
