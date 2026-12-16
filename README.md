# Crypt with Agent Drafts

Choose **Agent Drafts** in the sidebar or press **G** then **M**. The count covers saved drafts created through MCP across your visible accounts. Use **Drafts** to include messages you wrote yourself. The list shows up to 300 of the newest drafts in the selected view.

Select a row and press **Return** to review, edit or discard it. The creator label stays outside the email. Opening a draft never sends it. Existing send permissions still apply.

- On macOS, **Settings → General → Menu bar icon** starts off. The Dock badge and background service have separate settings.
- MCP clients can use `list_drafts` with `{"agents_only":true}`. With desktop control enabled, `open_mailbox` accepts `{"mailbox":"@agent-drafts"}`.
- Use matching builds of the service and client. The service records the creating client on new MCP drafts. Older drafts without that information remain in **Drafts**, even after an agent edits them.

## Upstream development notes

A universal inbox client on synthetic mail: a native desktop app built with [Rune](https://github.com/anomalyco/rune) for macOS, Linux and Windows (only macOS has been built and run so far). `crates/inbox-core` holds the mail model, the seeded mailbox, the four layout presets and the actions; `apps/desktop` is the Rune app over it. `web/` is the earlier web prototype.

```sh
cargo run -p inbox-desktop                 # the app
cargo run -p inbox-desktop -- --large      # about 4,000 conversations
cargo run -p inbox-desktop --example list  # the message list on its own (also: thread)
```

Keys: J and K (or the arrows) move, Return opens, E archives, # deletes, S stars, Shift-U marks unread, R replies, Z undoes, Escape goes back, Cmd-K (Ctrl-K on Linux and Windows) opens the command menu and Cmd-, settings. Settings are saved in the platform's config folder (`ly.anoma.inbox/prefs.json`).

Stills come from Rune's headless renderer, with no window: `target/debug/inbox --snap out.png --scene classic --theme dark --size 1180x760` (`--list-scenes` names the rest). `docs/progress` holds stills and short recordings made this way (`--script` with `--video`), with a log of what each shows. Notes on Rune are in `docs/rune-notes.md`.
