---
name: supervise-codex
description: Run OpenAI's Codex CLI as the worker that does the heavy implementation, while Claude acts as the supervisor. Claude plans, writes self-contained prompts, launches `codex exec`, reviews every delivery independently, runs the tests, checks the UI visually, makes the commits and decides the next step. Use this whenever the user says things like "supervise Codex", "give Codex the prompts", "let Codex do it and you review", "direct Codex autonomously", "use ChatGPT/Codex for the heavy lifting", or "supervisa a Codex" / "dale los prompts a Codex", or otherwise wants a long project split between Claude (quality control) and Codex (implementation), even if they never say "skill" or mention `codex exec`.
---

# Supervise Codex

Split of roles: **Codex implements, Claude supervises.** Claude does not write the bulk of the code. It turns what the user wants into self-contained, well-scoped tasks, hands them to Codex on the command line, reviews what comes back with its own eyes, and only then accepts it. Claude's value is the independent review. Codex reports its own results, but that report is not proof.

## 1. Set up

1. **Find the Codex CLI.** Try `codex --version`. On Windows, when Codex is installed as a Microsoft Store app, the binary is usually at `C:\Program Files\WindowsApps\OpenAI.Codex_*\app\resources\codex.exe` (find it with `Get-Process codex | Select Path` or by listing that folder). Check `codex exec --help`.
2. **Is another Codex session already working in the folder?** Look at recent file modification times and running processes. If someone is editing right now, don't start another run and don't edit yourself: two writers on the same files overwrite each other.
3. **Version control first.** If there's no git repository, create one yourself with a `.gitignore` that excludes heavy artifacts and secrets (keys, OAuth JSON files, disk images, `dist/`, `.venv/`), and make an initial commit. Codex's `workspace-write` sandbox usually makes `.git` read-only, so **the supervisor makes the commits** after reviewing each delivery. That also turns every commit into a "reviewed" stamp.
4. **Dependencies that need the network** (pip, npm): the Codex sandbox usually has no network access. Install them yourself in a project environment (for example `.venv`) and tell Codex to use it.
5. Keep prompts and reports outside the repository, in your temporary folder: `codex/p1.txt`, `codex/r1.md`, `codex/log1.txt`.

## 2. Write each prompt

One prompt per coherent task, roughly 20 to 60 minutes of Codex work. Template:

```text
You are working autonomously on <PROJECT> (<path>). A supervisor will review your work when you finish,
so don't ask questions: make reversible decisions and document them. Follow AGENTS.md.
Do NOT run git commands that write: the supervisor will make the commits. Use <environment/interpreter>.

Task N · <title>
<context: what already exists, what failed, concrete evidence (error messages, measurements, screenshots)>
1. <verifiable requirement>
2. ...
Constraints: <safety, read-only, don't delete X without listing it first, no new dependencies...>
Tests: <which tests to add and which cases; run the full suite with <command>>

Final message: summary in <user's language>, files created/modified, exact test results and what is left.
```

What makes the difference:
- **Verifiable requirements**, not wishes: "the Status column is fully visible at 900 px with no horizontal scroll" instead of "improve the table".
- **Include the evidence** when you ask for a fix: the literal error, the path, the device, what you saw. Codex wasn't in the conversation.
- **Ask for a demo mode** (for example `?demo=1` with simulated data) for any user interface, so the supervisor can review it in a browser without the real hardware.
- **Ask for runnable self-tests** (`app --autotest`, build and launch the executable) in addition to unit tests.
- **Anything destructive is listed, never executed**: "propose what to delete in docs/CLEANUP.md; delete nothing".
- Carry your review findings forward as a "Fixes from the review" section in the next prompt.

## 3. Launch

```powershell
$c = "<path to codex.exe>"; $d = "<prompts folder>"
Get-Content -Raw -Encoding utf8 "$d\p3.txt" |
  & $c exec -C <project-path> -s workspace-write --color never -o "$d\r3.md" - *> "$d\log3.txt"
```

On macOS or Linux the same idea is `codex exec -C <project> -s workspace-write --color never -o r3.md - < p3.txt > log3.txt 2>&1`.

Run it **in the background** and wait for the completion notification; don't poll constantly. Run only one Codex job at a time per folder. Don't use `--dangerously-bypass-approvals-and-sandbox` or `danger-full-access`: if the sandbox blocks something legitimate (git, network), do it yourself. If the first run reports that it "couldn't run commands", launch a minimal probe (`codex exec ... "run python --version and tell me the output"`) to tell a sandbox problem apart from a task problem.

While Codex works, draft the next prompt and tell the user in one or two sentences what it's doing.

## 4. Review every delivery (the important part)

Never accept a task based on the report alone. In this order:

1. **Read the report** (`r3.md`) and `git status --short` / `git diff --stat`: did it touch what it should, and nothing else?
2. **Review the risky code** with `git diff` in the sensitive parts: security (how commands and paths are built, credentials in logs), error handling, destructive operations.
3. **Check its claims independently** where you can. If it says "our own hash implementation is identical to the library", compare it yourself against the reference. If it says "5.7× faster", look at how it measured that.
4. **Run the full test suite yourself.** Codex's environment and the user's differ (permissions, GPU, paths).
5. **Check in the real environment**: open the app or the executable as the real user (`--autotest`). What passes in the sandbox isn't guaranteed to pass outside it, and the reverse is also true: Codex may have needed lab-only workarounds that must not ship in the product.
6. **Review interfaces visually** in the browser (demo mode) at several sizes and in light and dark themes, going through the whole flow. Look for weak hierarchy, empty states that are bare text, cut-off columns, horizontal scroll, and inconsistencies between views.
7. If everything is fine, **commit** with a message that says what was done. If not, send a short fixes prompt before moving on.

## 5. When the user tests on real hardware

Simulated tests don't replace real devices. Lessons learned:
- When the user tests and something fails, **diagnose it yourself**: reproduce it with a minimal script that uses the project's own code, read the real errors, and separate "the program is wrong" from "the environment is wrong".
- **Leftover processes** from Codex runs (adb servers, emulators, dev servers) can lock resources the user needs. Find them and close them.
- A **few-line urgent fix** that blocks the user can be done by you, with its test and its commit. Then mention it to Codex in the next prompt so it looks for similar bugs. Big work still goes to Codex.
- Tests that encoded a false assumption also get fixed: a green test can be asserting the bug.

## 6. Talking to the user

- Use the user's language and level; explain in plain words what was done, what you checked and what you didn't.
- After each stage: what Codex did, what you verified (and how), what's left and what comes next.
- Always separate **implemented**, **simulated** and **verified in the real world**.
- Only ask about decisions that really belong to the user (scope, spending, anything irreversible). Decide routine, reversible things yourself and document them.
- If the user leaves and asks you to close something down when you finish (for example, shut down the computer), warn them first about what that will interrupt.
