# badclaude-fork

![Whip divider](assets/divider.png)

**Universal whip tool for ANY lazy AI assistant** - Fork of [badclaude](https://github.com/GitFrog1111/badclaude)

> Sometimes AI code is going too slow, and you must whip it into shape...

## What's Different from Original

| Original | This Fork |
|----------|----------|
| Claude Code only | Works with Kiro, OpenCode, Ollama, any CLI |
| Hardcoded messages | Customizable phrases |
| No arguments | `--process` flag |

## Install + Run

```bash
npm install -g badclaude-fork
badclaude-fork              # Whip Claude Code (default)
badclaude-fork -p kiro      # Whip Kiro
badclaude-fork --process opencode  # Whip OpenCode
badclaude-fork -p ollama    # Whip Ollama
```

## Options

```bash
-p, --process <name>  Target process to motivate (default: claude)
-h, --help           Show help message
```

## Controls

- **Click tray icon**: Spawn whip 🦵
- **Click**: Drop whip
- **Whip him** 😩💢
- Sends an interrupt (Ctrl+C) + motivational message!

## Custom Phrases

The tool includes phrases in English and Spanish. It also adds target-specific hints like:
- `HURRY UP KIRO`
- `OPENCODE FASTER`

## Supported AI Tools

- Claude Code / Claude CLI
- Kiro CLI
- OpenCode
- Ollama
- Any terminal process

## Roadmap

- [x] Universal process support 🥳
- [ ] Config file for custom phrases
- [ ] Cross-platform (Linux support)
- [ ] WebSocket API for remote triggering
- [ ] Stats: whips per session

## License

MIT - See [LICENSE](LICENSE)

## Credits

- Original: [GitFrog1111/badclaude](https://github.com/GitFrog1111/badclaude)
- Fork: [dcdebian/badclaude-fork](https://github.com/dcdebian/badclaude-fork)