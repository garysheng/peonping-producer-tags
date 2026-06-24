# producer_tags — Hip-Hop Producer Tags

A [peon-ping](https://github.com/PeonPing/peon-ping) / CESP v1.0 sound pack of iconic hip-hop producer drops, mapped onto your coding agent's events. Every time Claude Code (or any CESP-compatible CLI) starts a session, finishes a task, or hits an error, you get a producer tag.

Cut from a single "Every Producer's Tag" compilation, segmented on silence, loudness-normalized, and trimmed tight.

## Tags included (9 clips)

| Producer | Fires on |
|---|---|
| Metro Boomin — "want some more" | session.start / input.required |
| 808 Mafia | session.start / resource.limit |
| DJ Mustard | task.acknowledge |
| Quay Global | task.acknowledge |
| Jetsonmade | task.complete |
| Wheezy | task.complete |
| Take a Daytrip | task.complete |
| Metro Boomin — "if Young Metro don't trust you" | task.error / resource.limit |
| Benny X | task.error / input.required |

The event mapping leans into the meaning of each drop: completions get "made another one" / "outta here," errors get "if young Metro don't trust you."

## Install

```bash
# from a local clone
peon packs install-local /path/to/producer-tags
peon packs use producer_tags

# preview it
peon preview                 # plays the session.start drops
peon preview task.complete   # plays the completion drops
peon preview --list          # lists all categories
```

## License

`fair-use`. These are short producer identifier drops sampled from copyrighted recordings, included for personal, non-commercial use only. All tags remain the property of their respective producers and rights holders. Not for redistribution or commercial use.
