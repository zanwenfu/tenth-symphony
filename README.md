# Tenth Symphony

Beethoven wrote nine. The tenth is yours.

Describe a place, a feeling or a story. Claude writes a score for orchestra, an orchestra of recorded instruments plays it, and you get a link to hear it in a concert hall.

## Install

```
claude plugin marketplace add zanwenfu/tenth-symphony
claude plugin install tenth-symphony@tenth-symphony
```

Then, in Claude Code:

```
/tenth-symphony:compose the first snow of the year
```

You can also ask in your own words: "Write a short piece for strings and harp about my grandmother's garden."

## What it does

The plugin adds one skill and one remote MCP server, `https://tenthsymphony.com/mcp`. No account or key is needed. Claude writes the score on your own plan and sends it to the server, which checks it and records it.

| Tool | What it does |
| --- | --- |
| `read_guide` | The score format, the instruments and the craft of writing for this orchestra |
| `write_score` | Saves a score as a draft and checks it |
| `edit_score` | Changes a draft and checks it again |
| `read_score` | The text of a draft or a recorded piece |
| `record_score` | Has the orchestra play a draft, and returns a link |
| `recording_status` | Whether the recording is ready |

## Good to know

- Anyone with a piece's link can hear it and read its score. The links are not listed anywhere.
- A piece can be up to 5 minutes long. You can have up to 12 pieces recorded a day.
- The server receives the scores Claude sends it, not your conversation or files. See the [privacy page](https://tenthsymphony.com/privacy).

Questions: hello@tenthsymphony.com
