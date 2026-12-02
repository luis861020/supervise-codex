# supervise-codex

A [Claude Code](https://claude.com/claude-code) skill that splits a software project between two AI agents:

- **Codex CLI** (OpenAI) does the heavy implementation through `codex exec`.
- **Claude** supervises. It plans the work, writes self-contained prompts, reviews every delivery on its own, runs the tests, checks the UI visually, makes the commits and decides what comes next.

The idea is simple. An agent's report about its own work is not proof. A second agent that reads the diff, reruns the tests, opens the real app and looks at the screens catches what the first one missed.

## What the skill teaches Claude

1. **Setup:** find the Codex CLI (including the Windows Store install path). Create git before anything else; the supervisor makes the commits, because Codex's sandbox makes `.git` read-only. Install network dependencies outside the sandbox.
2. **Prompts:** an autonomous template with verifiable requirements, concrete evidence for every fix, a demo mode for UIs and runnable self-tests.
3. **Launch:** `codex exec -s workspace-write` in the background, one job at a time, never with the sandbox disabled.
4. **Independent review:** read the diff, inspect the risky code, verify claims against references, rerun the suite, test as the real user, and check the UI in a browser at several sizes and themes.
5. **Real-hardware testing:** diagnose failures directly, clean up leftover processes, apply tiny urgent fixes yourself, and fix tests that assert the bug.
6. **Communication:** keep implemented, simulated and verified-in-the-real-world clearly apart.

## Where it came from

The skill was written after a real project in which Claude directed Codex through about a dozen tasks to build a portable Windows backup and file-recovery app. That work covered native protocol engines, a WebView2 desktop UI and a PyInstaller executable. The review loop caught layout bugs, a lab-only workaround and an Android handshake bug that only appeared on a physical phone. The fix for that bug landed with its test and its commit.

## Install

Copy the `supervise-codex` folder into your Claude Code skills directory:

```bash
# macOS / Linux
cp -r supervise-codex ~/.claude/skills/
```

```powershell
# Windows
Copy-Item -Recurse supervise-codex "$env:USERPROFILE\.claude\skills\"
```

Then ask Claude something like *"Supervise Codex: build X, give it the prompts and review each step."*

**Requirements:** Claude Code, and the Codex CLI installed and signed in (`codex --version`, `codex exec --help`).

## Translations

- Spanish (original): [`translations/es/SKILL.md`](translations/es/SKILL.md). To use it, install it as its own folder named `supervisar-codex`.

## License

[MIT](LICENSE)
