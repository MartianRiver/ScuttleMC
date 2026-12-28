# Security

Report vulnerabilities privately through GitHub: the **Security** tab of this repo, then **Report a vulnerability**. Please don't open a public issue for anything that could be abused.

Useful things to include: the version or commit, what you did, what you expected and what happened, and whether it needs a particular config (`config.yml` values, the bot's env file, a Paper version, WorldGuard).

ScuttleMC is a hobby project run by one person, so replies are best effort. These are taken seriously, because they're what keep a server of kids safe:

- a model or a player getting past the plugin's tool allowlist, its spend and rate caps, or the kill switch,
- the body breaking or changing something a player built,
- getting orders to the body without a valid token, or making it run a command or flood chat.

If you run it, keep the body's API on localhost and reach it through a tunnel, keep the RCON port off the internet, and keep `bot/.auth-cache/` private, since it holds the bot account's login.

Only `main` gets fixes.

Never put an API key, RCON password or token in an issue, a PR or a log you attach. If you leaked one, rotate it first.
