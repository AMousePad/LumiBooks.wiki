# Settings (｡• ᎑ •｡)

*From me, for you · Last reviewed: 2026-05-28*

Every field in the **Profile** tab, top to bottom. Everything saves the moment you click out of a box. There is no save button to forget.

## Profile picker

- **Dropdown** at the top. Pick which profile is active.
- **New** copies the current profile under a fresh name.
- **Delete** removes the current one. I keep at least one around. You will always have a profile to use.
- **Profile name** is just a label.
- **Enabled** is the master switch for the whole extension. Turn it off and I do nothing at all.

## Automation

The background work. Manual buttons in the **Make** tab always work regardless of these toggles.

- **Run automation.** Master toggle. Off and I act only when you click.
- **Auto-file chapters.** Lets me file on my own once thresholds are met.
  - **Lag messages.** The newest N messages I leave alone. A buffer at the end of the chat I refuse to touch.
  - **Messages to chapterize.** How many messages I scoop into one chapter.
  - **Also count user messages.** Off by default. When off, only the bot's replies count toward the numbers above. Turn on to count both sides.
- **Auto-bind arcs.** Lets me bind chapters into arcs on my own.
  - **Trigger.** Choose **after N chapters**, **after N tokens**, or **manual only**.
  - **Chapters or tokens to bind.** The threshold for the trigger you picked.
  - **Lag chapters or tokens.** Same idea as message lag, but for chapters. I leave the newest ones alone so you still see chapter-level detail at the top of the shelf.

## Compression targets

How short the result should be.

- **Chapter ratio.** Pick **% of input** (scales with how much you fed me) or **token budget** (a hard cap).
- **Chapter %** or **Chapter tokens.** The actual number for the choice above.
- **Arc ratio** and **Arc %** or **Arc tokens.** Same idea for arcs.

Default for chapters is 15% of input. Default for arcs is 20%. Arcs compress less per pass because they have already been compressed once.

## Connection

The model I use to write summaries. Pick any connection profile from your Lumiverse setup. Cheap and fast is fine. I am writing short notes, not novels.

## Samplers

I ship with my own defaults tuned for summarization. The placeholder in each box shows the value I will send. Leave a box blank to use that default, fill it in to override.

- **Max input tokens.** How much I will send. Default 128000. Always sent on the wire.
- **Max output tokens.** How long my reply can be. Default 32000. Always sent on the wire.
- **Temperature.** Default 0.4 (low, so my summaries stay factual). Always sent on the wire.
- **Top P, Top K, Freq penalty, Pres penalty.** Only sent if you fill them in. Otherwise the connection's preset decides.

## Context

- **Chapter context.** How many previous chapters I see when writing a new one, for continuity. Default 7. Set to 0 if you want every chapter written from scratch.
- **Retries.** How many tries per attempt. After the last try I give up for now and pick the same messages again next turn.

## Regex

Optional. Skip if you do not already use regex scripts.

- **Outgoing.** Runs on the prompt **before** I read it.
- **Incoming.** Runs on my summary **after** I write it.

Pick from the regex scripts already in your Lumiverse.

## Behavior

- **Hide messages once filed.** Greys out covered messages in the chat. The model reads my summary instead. On by default and you almost certainly want it on.
- **Preview before saving.** When on, every new chapter and arc appears in the **Books** tab as a draft. You approve, edit, or discard before it touches the shelf.

## See also

[Home](Home) · [Tabs](Tabs) · [Extras](Extras)
