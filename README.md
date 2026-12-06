# Viral Hooks

An agent skill that writes the opening hook of a TikTok, Instagram Reels or YouTube Shorts video: the spoken line, the on-screen text and the first frame. It then sets up a test against the account's own usual reach.

It is built on Volume's post [top 0.1% viral hooks on tiktok right now](https://x.com/usevolume/status/2128536227683119473) (4 December 2026). The post lists the ten hook formats that broke out most often in Volume's library of TikTok and Instagram posts as of 3 December 2026. For each format it gives the median lift over the account's usual reach, how many breakout posts and accounts used it, and what was on screen. The skill keeps those numbers with attribution and writes its own guidance and examples.

## The ten formats

| Format | Lift | Breakout posts |
|---|---|---|
| POV: you [relatable situation] | 11x | 342 |
| [Thing] before and after [change] | 11x | 25 |
| Day [N] of [chasing a goal] | 9.7x | 75 |
| If you [situation], [know this] | 9.6x | 556 |
| Ranking every [choice] by [tier] | 9.5x | 74 |
| I [did this] and [what happened] | 8.9x | 809 |
| Why do people [common habit]? | 8.8x | 1,028 |
| Nobody tells you [hidden fact] | 8.7x | 210 |
| How to [get the result] | 8.5x | 665 |
| [Item] for under $[price] | 8.4x | 357 |

## What it does

Give it a topic or product, an audience and what you can film. It will:

- **Pick three formats** that fit your content and what you can film, and say how strong the evidence for each is. "Before and after" ties for the top lift but rests on only 25 posts, and the skill says so.
- **Write two hooks per format** in three layers: what you say, what's on screen for muted viewers, and what moves in the first frame. Each says by which second the video pays off the promise.
- **Name the one to film first.**
- **Set up a test:** your baseline is the median views of your last 20 posts. Each format gets at least three posts, scored as a multiple of that baseline plus the 3-second hold rate. You keep the winners and drop the rest.
- **Keep you honest:** it never puts a number, result or credential in a hook unless you gave it. Missing facts become `[slots]` listed under "Check before filming".

It writes in your audience's language. The formats carry over to other languages.

## Install

Claude Code:

```
/plugin marketplace add salismt/skills
/plugin install viral-hooks@salismt-skills
```

Other agents (Codex, Cursor, OpenCode and others):

```bash
npx skills add salismt/viral-hooks
```

Or copy `skills/viral-hooks/` into your agent's skills folder.

## Evals

`skills/viral-hooks/evals/` holds test cases. Each has a prompt, the expected outcome and graders. Without the skill, an agent typically returns twenty-plus generic hooks with no first pick. Some of those hooks carry facts it made up, and it never measures them against the account's usual reach.

## Credits

Format names and figures: [Volume](https://x.com/usevolume), library data from TikTok and Instagram, 3 December 2026. The data is a snapshot and will date. Use newer numbers when you have them.

## License

MIT.
