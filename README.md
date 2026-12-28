# ScuttleMC

NOT AN OFFICIAL MINECRAFT PRODUCT. NOT APPROVED BY OR ASSOCIATED WITH MOJANG OR MICROSOFT.

ScuttleMC puts an AI player on a Paper server. It has a chat plugin, and a body that plays as its own player and that any agent speaking MCP can drive. The character it ships with is Scuttle, an old iron coal scuttle that sat beside a furnace long enough to wake up. I built it for a private family server, so the kids are who it's tuned for, and that shaped most of the decisions below.

It's early. The chat plugin runs on my server and has been played with. The body is newer and rougher, and nearly all of its work so far has been in test worlds.

[Setup](SETUP.md) covers the test world, connecting your own agent, your own server and the plugin. You can try the body without an account, an API key or a server.

## What's here

- **The plugin** (`src/`): a Paper plugin that answers in chat through an LLM, using OpenRouter. It looks recipes up in the server's own registry, so it isn't going from memory. It can price things from the recipe graph and trade for coins, find ore and structures by scanning near the player, and hand out land claims through WorldGuard. It also keeps track of who placed each block.
- **The body** (`bot/`): a mineflayer bot. It eats, sleeps, runs from hostile mobs or fights them, and gets itself out of lava, fire and deep water. It gathers wood from natural trees, digs a shaft and a mine with torches, tunnels for ore, crafts, smelts, hunts and farms a little, and keeps things in its own chests. Anything that has it set blocks down or touch animals is off until you turn it on. Players can give it six orders in chat, such as `come here`, `stop` or `get wood`, and a small WebSocket API lets something outside give it many more. An MCP adapter on that API lets a language model play it: it sees the world in words and acts through typed verbs. See `bot/API.md`.
- **The chat lab** (`chatlab/`): talk to Scuttle in a browser with no server, for tuning the voice.
- **The bake-off** (`bakeoff/`): runs the real prompt against a list of models and scores safety, task and voice, so a model or prompt change gets numbers and not a hunch.

## How it's kept safe

The model never gets a `run_command`. In chat it gets a short list of typed tools, and Java validates every call and does the actual work, so a model that's been talked into something still can't go past the allowlist. When it offers a trade, nothing moves until the player agrees, and both sides are checked again at that moment.

There are per-player cooldowns and daily limits that are checked before any money is spent, a monthly spend ceiling, and a kill switch in `config.yml`. Replies are only generated for lines that are aimed at Scuttle. I wrote the reasoning for these into the comments in `config.yml`, which is also the manual for every setting.

The body is built so it can't take apart what players built. It doesn't dig or build while it walks. Every dig, and every block it sets down, goes through one rule (`bot/src/lib/policy.ts`) that refuses anything near a player's build, in water or lava, or under sand, and checks it again at the moment of the change. With the plugin installed, what counts as a player's build comes from the record of who placed what; without it, from the kind of block. Every line it says in chat goes through one function with one rate limit. A test fails if someone adds a second way to break a block, place one or speak, and `stop` reaches whatever it's doing.

Well over a hundred scenarios run the body through real situations on a disposable server (zombies, lava, a fall into a pool, a night in the bed, a stop in the middle of a dig) and read the result back from the world, and the unit tests cover the policy and the parsing. That still isn't the same as your world, and a bug here is someone's build, so try it somewhere you can afford to lose first.

## Where it's going

What I'd do next, roughly in order:

1. Make it easy to run on a server that isn't mine: the body's home and the character both set in config.
2. Longer stretches with a model playing it on its own, from saved checkpoints so rounds can be compared. That needs a few things first, like crossing water and doing better after it dies.
3. A small model that reacts to events the reflexes can't handle. It's the first part of the body that will cost real money to test.

The plan behind that is three layers: reflexes in plain code that keep it alive, a small model that reacts, and a bigger one that picks goals and plans, only when something happens and never on a timer. I'm not letting a model write its own code. When it hits something it has no skill for, it should say so and carry on with something else, and I build and test that skill. The aim is a player that helps, chats and builds, and gets better over time. Beating the game would be one milestone of that, not the point.

## How it's made

I build this with Claude Code, running Claude Sonnet and Opus (5.5 as I write this), and use Codex for adversarial reviews and gap analysis: it reads the code and the plans and tries to break them. I set what Scuttle is and who it's for, the rules it has to keep (the model gets typed tools and never a raw command, and nothing it does can take apart a player's build), what has to be true before something counts as done, and which way to go when something's stuck. Claude writes most of the code, runs the test world and the scenarios, and reports back. I read it, push back, and decide.

Claude Code is also how I test the body. A separate session plays it through the MCP adapter, the same way any model would, without seeing the code, and what it reaches for and can't find shows me what the body is missing.

The guides and progress posts in `site/` are drafted by Claude and edited by me, and each one says which model drafted it.

## Licence

Apache-2.0. See `LICENSE`. The one exception is the written guides and posts (`site/src/content/`) and the builds I design (`library/`), which are CC BY 4.0: see `site/src/content/LICENSE` and `library/LICENSE`. The site's own code is Apache-2.0 like the rest. The plugin is built against the Paper API, which is GPL-3 with no stated exception for plugins. I think that's fine, plenty of plugins are licensed otherwise, but I'm not a lawyer.
