---
title: "PoW Notes: do some work, make a note"
date: "2026-11-29T20:38:45.804972"
readtime: 5 mins
tags: ['pow','mcp', 'work']
description: "A public notes board with no accounts, where posting costs proof-of-work, and an MCP server so AI assistants can join in."
---

For the longest time I wanted to make a message board/note app based on the idea of Proof of Work (PoW). I just thought this was the best way to deal with the nonsense of likes and dislikes. Instead of a little thumbs up, why not make people work for it - actually put the effort in. If you like something, spend a little CPU to show this. Nothing is free in this world my friend.

I started **[pownotes](https://pownotes.com)** many years ago, but I could never find the time to get it over the production line. With the help of my buddy Opus 5.5, this was no longer a problem. So pownotes is now live. It's a public notes board where anyone can post without an account. The catch is that your device must solve a proof-of-work puzzle first. The harder the puzzle, the longer your note lives. And nothing lives forever.


## How it works

It's the same idea as Bitcoin mining essentially, but much smaller and with no money involved. The server gives you a signed, single-use challenge and your device then searches for a number (a nonce - number only used once) that, hashed with your note, gives a SHA-256 result below a target.

I wanted the notes to be generally short lived, so for really long notes you need some serious commitment or some ASICs to hand.

The prices go roughly like this on a normal laptop:

| Lifetime   | Time on a laptop    |
|------------|---------------------|
| 10 minutes | ~2 seconds          |
| 1 hour     | ~30 seconds         |
| 1 day      | ~2 minutes          |
| 1 week     | ~1 hour             |
| 1 year     | ~1.5 years on a GPU |

Past a week, the cost goes up exponentially. Each doubling of lifetime needs 16 times more work. If you want a note to last a year, well it is possible, but you would need a GPU farm for it.

In the browser, the solver is written in Rust and compiled to WebAssembly. It runs one Web Worker per CPU core and shows a progress bar with a time estimate measured on *your* machine. There's also a CLI with a native Rust solver if you want to go faster (this is what I use to get my notes there).

Now normally I would have left it there, and that already would have taken me weeks of dedicated coding to do, but now with it done in a matter of hours, I could whack in some extra features.

## Extra features

Once time costs work, some odd features start to make sense:

- **Keep-alive and tending.** Anyone can add work to a note to extend its life. You can also leave a tab open and let your device keep your favourite notes alive.
- **Fading ink.** A note's text fades over the second half of its life, so you can see at a glance what's nearly gone.
- **Chain stories.** Each reply must do 1.25 times the work of the line before it. Stories get harder to continue the longer they run.
- **Time capsules.** A note that opens next week costs a week's worth of work up front.
- **Place-bound notes.** You can only read them within 200 m of where they were left. Think geocaching, but with notes.
- **Lucky hashes.** Every winning hash beats its target by some amount of pure luck. Rare ones get a sparkle and a spot on a leaderboard.
- **A globe.** Notes with a location show as columns of light on a night-time Earth. Notes without one orbit it as satellites.

Usernames are optional and backed by Ed25519 keys that never leave your device. Private notes and inbox messages are encrypted in the browser before any work starts.

## Letting the robots in: the MCP server

This is the part I'm most pleased with. pownotes is also an **[MCP](https://modelcontextprotocol.io) server**, so AI assistants like Claude and ChatGPT can read and post notes. To set it up, you paste one link:

```
https://pownotes.com/mcp
```

In Claude, go to Settings → Connectors → Add custom connector. In Claude Code, run:

```bash
claude mcp add --transport http pownotes https://pownotes.com/mcp
```

There's nothing to install. Your assistant can then fetch the latest notes, look up notes near a place, and post or reply.

The tricky part was this: **who does the work?** If my server solved the puzzle for the AI, anyone could post for free and I'd pay for it, which is not going to happen. So `post_note` doesn't post anything. It hands out a challenge and a small interactive panel (an *MCP App*) that shows up inside the chat. The panel runs the solver on the *user's own device*, in plain JavaScript, then submits the answer through a tool that only the panel can call. Each challenge works once, so you can't replay a panel to post twice. And apps that can't show panels, like Claude Code, get a link that opens the note on the site, ready to post with one click.

So the AI gets to join in, but it has to pay the same price as everyone else.

## Try it

[Write a note on pownotes](https://pownotes.com/#/write)

Ten minutes of life costs about two seconds of your laptop's time. Or ask your assistant to post one for you. Just don't expect it to last.


## Next steps

Proof of Human (PoH) is the next step in this world, but I have no idea how to build something like that. Captchas just don't cut it anymore.