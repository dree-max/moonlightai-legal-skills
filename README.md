# MoonlightAI Legal Team Skills

AI-powered legal team capabilities for both OpenClaw (Telegram) and Claude Code.

## Repository Structure

```
moonlightai-legal-skills/
├── claude-code/
│   └── SKILL.md          # Claude Code skill
├── openclaw/
│   ├── agent.md          # OpenClaw agent description
│   └── agent/
│       └── agent.json    # OpenClaw agent config
└── README.md
```

## Two Versions

### Claude Code (`/claude-code/`)
- Full-featured skill for Claude Code
- Comprehensive instructions for 7 capabilities
- Tools: Read, Write, Edit, Glob, Grep, WebFetch, WebSearch, Bash
- Use with `/moonlightai-legal` or describe legal task

### OpenClaw (`/openclaw/`)
- Telegram bot agent configuration
- Concise instructions for conversational interface
- For use in OpenClaw Telegram bot
- Copy `openclaw/agent/` folder to your OpenClaw agents

## Capabilities (Both Versions)

1. **Contract Review** - Severity ratings, cross-reference checking, counter-language
2. **Legal Research** - Parallel research with citation verification
3. **Document Drafting** - NDAs, MSAs, SOWs, employment agreements
4. **Client Communications** - Emails, letters, memos in firm voice
5. **Due Diligence** - Transaction due diligence checklists
6. **Regulatory Analysis** - Multi-jurisdiction compliance mapping

*(Claude Code also includes Redline Production)*

## Installation

### Claude Code
Copy `claude-code/SKILL.md` to:
```
~/.claude/skills/moonlightai-legal/SKILL.md
```

Then use with:
- `/moonlightai-legal` command
- Or describe your legal need directly

### OpenClaw
Copy the `openclaw/agent/` folder to your OpenClaw agents directory:
```
~/.openclaw/agents/legal-team/
```

## Quality Standards

- Lead with bottom line
- Cite specific authorities
- Flag all uncertainties
- Provide actionable recommendations
- Flag jurisdiction-specific issues
- All output requires attorney review

## License

MIT License - MoonlightAI Solutions
