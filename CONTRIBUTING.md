# Contributing

To start contributing, you need to install [Bun](https://bun.sh/)

1. Install Bun using curl
    - `curl -fsSL https://bun.sh/install | bash`
      or if you're on Windows:
    - `powershell -c "irm bun.sh/install.ps1 | iex"`

2. Clone the repository.
    - `git clone https://github.com/hanami-osu/bot`

3. Navigate inside the directory and install the dev, and normal dependencies.
    - `cd bot && bun install`

4. Install the ESLint extension in your IDE. ESLint handles both linting and formatting (through its stylistic rules).

5. Copy `.env.template` to `.env` and fill it out with your API keys (see below to see how).

## Getting API keys

You need to fill `.env` with the appropriate API keys to make the bot work. Here's how:

### DISCORD_BOT_TOKEN (your bot's token)

1. Go to [Discord's developer portal](https://discord.com/developers/applications) and create a new application.

2. Navigate to the `Bot` tab, seen on the left.

3. Reset its token and get the new one.

4. Enable the **Message Content** privileged intent. Prefix commands need it.

### OSU_ACCESS_TOKEN (optional, for the leaderboard command)

This is your osu! website session cookie. Beatmap leaderboards need an account with osu!supporter.

1. Go to [osu!'s home page](https://osu.ppy.sh/home) and press f12 to open up the developer page.

2. Navigate to the `Storage` tab. If you don't see it, click on the arrow and reveal the dropout box.

3. Inside `Storage` tab, click on `cookies` and `https://osu.ppy.sh`

4. Search for an item named `osu_session`

5. Copy its value and set it as `OSU_ACCESS_TOKEN`.

### OSU_CLIENT_SECRET and OSU_CLIENT_ID (osu! Auth)

1. Go to [osu! account settings](https://osu.ppy.sh/home/account/edit) and scroll until you see `OAuth` section.

2. Create a new OAuth application, give it a name (you can leave Callback URL part blank) and register it.

3. Edit your newly made application.

4. Copy its Client ID and Client secret, paste them into the env file and you're good to go.

### HANAMI_WEB_URL and BOT_LINK_SECRET (for /link)

`/link` creates a one-time link ticket on [Hanami Web](https://github.com/hanami-osu/web), which handles the osu! sign-in and stores the link in the bot's database. To use it locally, run Hanami Web by following its README.

1. Set `HANAMI_WEB_URL` to the root URL of your Hanami Web instance (for example `http://localhost:3000`).

2. Generate a secret with `openssl rand -hex 32` and set it as `BOT_LINK_SECRET` in both the bot's `.env` and Hanami Web's `.env`.

### ERROR_CHANNEL_ID (Optional - for error logging)

1. Create a Discord server for development/testing if you don't have one.

2. Create a text channel specifically for error logs (e.g., `#error-logs`).

3. Right-click on the channel and select `Copy Channel ID` (you may need to enable Developer Mode in Discord settings first).

4. Paste the channel ID as the value for `ERROR_CHANNEL_ID`.

### OWNER_ID (Your Discord user ID)

1. In Discord, right-click on your username/avatar and select `Copy User ID` (Developer Mode must be enabled).

2. Paste your user ID as the value for `OWNER_ID`.

### DEV (Development mode)

You don't need to set this yourself. `bun dev` runs with `DEV=true`, which registers slash commands only in the server given by `DEV_GUILD_ID`. `bun start` runs with `DEV=false` and registers them globally.

### Database Configuration (MariaDB/MySQL)

Hanami uses MariaDB (MySQL) with Prisma as the ORM. You need to set this up for the bot to run properly:

1. Install MariaDB/MySQL on your system or use Docker.
2. Create a database for the bot (e.g., `CREATE DATABASE hanami_bot;`). Keep it separate from Hanami Web's own database.
3. Set the `DATABASE_URL` in your `.env` to point to your database (e.g., `DATABASE_URL="mysql://username:password@localhost:3306/hanami_bot"`). Hanami Web's `BOT_DATABASE_URL` must point to this same database.

### Redis Configuration

This project uses Redis to remember button message data even after the bot was restarted:

1. Install Redis on your system:
    - **Linux/macOS**: `sudo apt install redis-server` or `brew install redis`
    - **Windows**: Download from [Redis for Windows](https://github.com/microsoftarchive/redis/releases)

2. Start the Redis server:
    - **Linux/macOS**: `redis-server`
    - **Windows**: Run the Redis server executable

3. Ensure the Redis connection string is configured in `.env`:
    - `REDIS_URL="redis://localhost:6379/0"` (this is the default and should work out of the box)

## Running the Bot

After setting up all the environment variables:

1. Make sure `.env` exists (`cp .env.template .env`) and has all the required values from the sections above.

2. Set up the database schema and generate the Prisma client:

    ```bash
    bunx prisma db push
    bunx prisma generate
    ```

3. Start the bot. For development, use `bun dev` so slash commands only register in your `DEV_GUILD_ID` server:
    ```bash
    bun dev
    ```
    `bun start` runs it in production mode instead.

## Development Guidelines

- Run `bun run check` (TypeScript and ESLint) and `bun test` before submitting
- Follow the existing code structure and patterns
- Test your changes thoroughly before submitting a pull request
- Make sure all environment variables are properly configured
