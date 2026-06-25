# The Tabs (｡- ˘ -｡)

*From me, for you · Last reviewed: 2026-05-28*

Five tabs across the top of my panel. Here is what each one is for.

## Books
![1782419139478](image/Tabs/1782419139478.png)
The shelf. Everything I have filed for the current chat lives here.

- **Status** at the top: total messages, how many are covered, how close I am to filing the next chapter.
- **Failure card** appears if my last try went wrong. It has a retry button.
- **Previews** sit here if you have asked me to wait for approval. You can edit the title and text, then accept or discard.
- **Quick actions.** File the next chapter, bind the next arc. When the backlog is large, **File all chapters (N)** and **File all arcs (N)** appear so I can drain everything that fits in one go.
- **Chapter and arc list**, newest first. Each row has buttons to edit, delete, or jump to the world book entry.

Each chapter and arc starts with a line like *3rd Summary Chapter Containing 10 Prior Turns* so the model can see at a glance what it is reading.

Delete a chapter and the messages it covered un-hide and slip back into the chat.

## Make
![1782419560318](image/Tabs/1782419560318.png)
Hand me the work directly.

- **Pick messages for a chapter.** Tick the ones you want, hit the button, I file them as a single chapter.
- **Pick chapters for an arc.** Same idea, just for binding existing chapters together.
- **Continuity** Allows you to select an existing memorybook to build ontop of in a new chat.

Messages already covered stay greyed so you cannot pick them twice.

## Profile
![1782419577632](image/Tabs/1782419577632.png)
The knobs. The biggest tab. Every field is explained on the [Settings page](Settings). The short version:

- **Profile picker** at the top. You can keep several profiles and switch between them.
- **Automation** decides whether I file on my own, or only when asked.
- **Compression targets** decide how short each chapter and arc should be.
- **Connection and samplers** pick the model I write with.
- **Regex** runs your scripts on the prompt before I read, or on the result after I write.
- **Behavior** toggles for hiding filed messages and showing previews.

## Prompts
![1782419591662](image/Tabs/1782419591662.png)
The exact text I send to the model when I write a chapter or an arc.

- **Memoria overrides.** Two boxes. **Memoria persona** is the system-prompt header that sets my voice. **Memoria short-comment rules** controls the little nyandere remark I drop at the end of every chapter. Both boxes start pre-filled with the defaults so you can see what I would otherwise use. Edit either to override for this profile. **Reset to default** restores it in two clicks, the button asks for confirmation. Both boxes accept Lumiverse macros (`{{user}}`, `{{char}}`, `{{pick::A::B::C}}`, and the rest of the macro reference).
- **Pick a preset** for chapters, and a separate one for arcs.
- **View the text** so you know what I am being told.
- **Save your current text** as a new preset.
- **Import** a SillyTavern Memory Books preset file as is. No conversion.

The defaults come from SillyTavern Memory Books with a few small adjustments. Leave them alone unless you want a specific style.

## Stuff
![1782419599699](image/Tabs/1782419599699.png)
My bio, a quick how-it-works, and the **Extras** section with the visibility tools and the master toggle for entry constancy.

- **Force constant entries.** When on, every LumiBooks lorebook entry (current and future) is marked constant so it activates without keyword matching. Flip it and I update every existing entry across all chats to match.
- **Re-hide covered.** Re-applies the exclude-from-context flag on every covered message.
- **Resync visibility.** Unhides messages whose chapter or arc no longer exists. Use this after editing or deleting entries directly in the Lorebook drawer. I also run this automatically when I notice an external delete.

## See also

[Home](Home) · [Settings](Settings) · [Extras](Extras)
