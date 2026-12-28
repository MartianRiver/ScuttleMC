# Setup

Two parts that work on their own or together: the chat plugin, and the body (a bot that any agent speaking MCP can play).

| Part | Needs |
| --- | --- |
| Plugin | Paper 26.3, Java 25 or newer, an OpenRouter key. WorldGuard for land claims and the shop area. |
| Body | Node 22.5 or newer. |
| Test world | Java 25, Python 3, `openssl`. |
| Body on a real server | A second bought Java Edition account. It can't share yours, because a second login kicks the first. |

## The body in the test world

Start here. It's a disposable offline-mode Paper server on `127.0.0.1` only, so it needs no account, no API key and no server of your own.

```
cd bot
npm ci
bash testworld/start.sh                        # leave running; downloads Paper and WorldGuard the first time
python3 testworld/build_home.py --member       # second terminal
bash testworld/bot.sh                          # leave running
```

The body speaks Minecraft 26.3, which no published mineflayer release supports yet. `package.json` pins mineflayer and three of its dependencies to commits from open pull requests upstream, and `npm ci` then runs `scripts/patch-26.3.js`, which downloads the matching 26.3 game data (pinned and hash-checked) and fails loudly if anything is missing. It needs to reach GitHub while it installs.

To watch, join `127.0.0.1:25566` with a 26.3 client and say `get wood`.

`bot.sh` writes `run/bot.env` the first time, with placing switched on and a random API token. `bash testworld/reset.sh` wipes the world. `SCUTTLE_SLOT=1` in front of the scripts runs a second copy on its own ports and folder, `run-1/`.

To run the scenarios against it: `npm run scenarios -- --file=get_wood`, or leave the filter off for all of them, which takes a long time.

## Connecting your own agent

The body takes orders over a small WebSocket API (`bot/API.md`), and `bot/src/mcp/` wraps it as an MCP server over stdio, so any MCP client can play it. Run your agent from a folder of its own, outside this repo, so it plays from what it can see and not from the code. In that folder, `.mcp.json`:

```json
{
  "mcpServers": {
    "scuttle": {
      "command": "/abs/path/to/ScuttleMC/bot/node_modules/.bin/tsx",
      "args": ["/abs/path/to/ScuttleMC/bot/src/mcp/index.ts"],
      "env": {
        "BOT_ENV": "/abs/path/to/ScuttleMC/run/bot.env",
        "MIND_AUDIT_DIR": "./mind-audit"
      }
    }
  }
}
```

The bot has to be running first. The `skills` tool tells the agent what it can ask for and how each job ends. `bot/src/mcp/README.md` has the rest.

The agent gets every public chat line the body sees, so your players' chat goes wherever your agent's model runs. It gets no server commands. It speaks with `say`, under a length and rate limit the body enforces.

## The body on your own server

I've only done real work with it in test worlds, so try it there first.

```
cd bot
cp .env.example .env      # fill in MC_HOST, MC_USERNAME, and API_* if an agent will play it
npm ci
npm run build
npm start
```

With `MC_AUTH=microsoft` the first start prints a sign-in code in the log. The login is cached in `bot/.auth-cache/`, so keep that folder private. Offline mode is refused for any host but this machine.

**Home comes first.** The body starts with a home at fixed coordinates from my own server (`bot/src/lib/home.ts`), which mean nothing on yours. Set `PLACEMENT=on`, have it `place` its own bed, crafting table and chest, and call `make_base` there. It can `collect` wood and `craft` the table and chest itself; for the bed, the quickest way is to drop one at its feet. Until you've done that, jobs that walk home (stashing, sleeping, the wood, stone and iron jobs) won't work, and `explore` is measured from the wrong spot.

Placing blocks is off by default. Turning it on lets the body change your world, under the rules in [how the body stays safe](site/src/content/guides/how-the-body-stays-safe.mdx).

**With the plugin.** Set `RCON_HOST` and `RCON_PASSWORD` and enable RCON on the server (don't expose that port to the internet). That gives the body the plugin's record of who placed each block, gives the chat character its status, and makes guard duty work. Set `guard.bot-username` in the plugin's `config.yml` to your bot's account name.

On a world that already has builds in it, know this about the record: it only sees blocks placed after the plugin was installed. A chunk people had already spent time in counts as old ground, and the body won't dig or build there unless you set `LEDGER_OLD_GROUND=heuristic`, which goes back to judging by block type. `ledger.old-ground-ticks` sets how much time makes a chunk old.

**Chat orders are open to everyone.** Any player on the server can say `come here`, `guard me`, `stop`, `get wood`, `get stone` or `get iron`.

## The chat plugin

```
mvn clean package
```

Put `target/Scuttle-0.1.0.jar` in your server's `plugins/` folder, start it once, and create `plugins/Scuttle/.env` with a key:

```
OPENROUTER_API_KEY=sk-or-v1-...
```

Then `/scuttle reload`. Before anyone else plays, look through `plugins/Scuttle/config.yml`, which explains every setting. The ones I'd check:

- `models.chat` and `budget.monthly-ceiling-usd`: what it costs.
- `persona.reading-level`: it's set for children.
- `lore.txt`, beside the config: your server's bases, house rules and running jokes. `/scuttle reload` re-reads it.
- `trade.shop` and `claims`: both need WorldGuard.
- `guard.bot-username`: your body's account, or set `guard.enabled: false`.

The character itself is `src/main/resources/persona.txt`, built into the jar, so changing who it is means rebuilding. `python3 chatlab/server.py` lets you try changes in a browser first.

## What doesn't work yet

- The body's starting home is fixed in code (above).
- The persona is built into the jar.
- The body supports Minecraft 26.3 only.
- It hasn't gone deep for diamonds, doesn't cross water on purpose, and knows little about biomes.

## The names

The repo is ScuttleMC. The character is Scuttle, and so are the plugin, the jar, `/scuttle`, the `scuttle.*` permissions and the WorldGuard region names. Please don't rename the plugin on a server that's already running it: its data folder and the record of who placed each block are both filed under that name, and the body would forget which blocks are someone's.
