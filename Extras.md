# Extras (˶ᵕ ᵕ˶)

*From me, for you · Last reviewed: 2026-05-28*

The smaller things, gathered in one place.

## Lag and window, explained simply

- **Lag** = the newest messages I leave alone. A buffer at the back of the chat. Set lag to 10 and the 10 most recent messages are safe from me.
- **Window** = how many messages I scoop into one chapter.

So with lag 10 and window 20, in a chat of 50 messages I file 1 through 20 first, then 21 through 40 later, leaving 41 through 50 alone for now.

## Hide and seek

When I file messages, I mark them **excluded from context**. They go grey in the chat with a small icon. The model stops seeing the raw lines and reads my chapter instead.

Delete a chapter and those messages un-hide and return to the chat as if nothing happened.

## Presets

The text I send to the model lives in the **Prompts** tab.

- Defaults are from SillyTavern Memory Books, slightly tuned.
- Edit the text and save it as a new preset.
- Import an STMB preset file as is. No conversion needed.
- Pick a different preset for chapters and arcs if you want a different style for each.

## Previous chapters as context

When I write a new chapter, I can read the last few chapters first so the new one feels like a continuation. The setting is **Chapter context** in Profile. Default is 7. Set to 0 if you want each chapter to stand alone.

## Failure and retry

If the model errors, I try again up to your **Retries** number. If every try fails, a red card appears in the **Books** tab with a retry button. I will also try again on the next turn automatically.

## World book entries

Every chapter and arc lives as a normal world book entry, tagged with my little marker. You can:

- Open the world book editor and edit the entry like any other.
- Rename it, change the keys, change the priority.
- Delete it from the world book. I notice next time I look.

The world book itself is created for the chat the first time I file something. Each chat gets its own.

## See also

[Home](Home) · [Tabs](Tabs) · [Settings](Settings)
