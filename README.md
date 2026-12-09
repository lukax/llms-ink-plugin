# llms.ink · 0.5.0

Read public websites, docs sections, GitHub repositories, PDFs and videos as llms.txt, and answer with links back to the source. Three skills and an `/ink` command use the llms.ink MCP server that the plugin adds.

## Example prompts

- Read https://docs.astro.build/en/getting-started/ and tell me how to start a new Astro project, with links.
- Make chaptered notes with timestamps from https://www.youtube.com/watch?v=VIDEO_ID
- Check the llms.txt published at https://example.com and write a fixed one into this repository.
- `/llms-ink:ink https://github.com/honojs/hono full`

## Skills and command

| | What it does |
| --- | --- |
| `ink-read-source` | Read a public link and answer with citations. |
| `ink-video-notes` | Turn a video's transcript into chaptered notes with timestamps. |
| `ink-llms-txt-fix` | Check your site's llms.txt and write a fixed one after you approve it. |
| `/llms-ink:ink <url> [full]` | Read a link's llms.txt index, or its full content with `full`. |

## What it runs and sends

- The plugin adds one remote MCP server, `https://llms.ink/mcp/claude`, run by llms.ink. Its three tools only read: `llms_txt` and `llms_full_txt` read a public link, and `check_llms_txt` checks an llms.txt file. It has no hooks or scripts, installs no packages and reads no keys or files from your machine.
- Each call sends llms.ink the public URL you asked about and the read options. llms.ink fetches that public source and returns Markdown. URLs and results are cached for 24 hours. Nothing else from the conversation is sent.
- Other models write parts of each result. llms.ink sends the page text to Claude Haiku 5.5 by Anthropic, or Gemini 3.1 Flash Lite by Google as a fallback, through OpenRouter, to write an index's titles and descriptions and to translate a result when you ask for another language. Cloudflare Workers AI transcribes speech in videos without captions (Whisper) and converts documents and photos to Markdown. None of them see your conversation.
- Without the MCP server, the skills and `/ink` fetch `https://llms.ink/<url>` or `https://llms.ink/full/<url>` instead. `ink-llms-txt-fix` writes a file only after you approve it.
- Anonymous use needs no key and has shared daily [limits](https://llms.ink/about/#limits). See the [privacy policy](https://llms.ink/about/#privacy).

## Install from GitHub

In Claude Code:

```
/plugin marketplace add lukax/llms-ink-plugin
/plugin install llms-ink@llms-ink
```

For context packs, dependency docs, live streams and other agents, see [llms-ink-skills](https://github.com/lukax/llms-ink-skills).

## Support

Use the [contact page](https://llms.ink/contact/) or open a [GitHub issue](https://github.com/lukax/llms-ink-plugin/issues). MIT license.
