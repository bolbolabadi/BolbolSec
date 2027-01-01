# Two Hotkeys, One Trust Boundary: What a Personal Clipboard-to-AI Launcher Reveals About Agent Input

![Two Hotkeys, One Trust Boundary: What a Personal Clipboard-to-AI Launcher Reveals About Agent Input](https://danielmiessler.com/images/two-hotkeys-ai-session.webp)

## What the post actually describes

The article walks through a personal workflow built around two global shortcuts. **Shift-Command-K** opens a fresh AI session; **Shift-Command-H** opens one that is already working on the contents of the macOS clipboard.

Both keys travel the same path. A small custom Mac app called **Chord** intercepts the keystroke before the foreground application sees it, which is what allows the shortcuts to fire from anywhere. Chord brings the terminal — named **Rex** in this setup — to the front and asks it to open a new tab in the home directory, then types a single letter and presses Enter. That letter is a shell alias declared in `.zshrc`:

```
alias k="bun $LIFEOS_DIR/TOOLS/lifeos.ts"
```

The script launches **LifeOS**, which starts **Claude Code** with the author's own material injected into the system prompt: working rules, personal preferences, and a page describing each agent. Shift-Command-H reuses the identical code path and simply appends a first prompt — `/ha`, an alias for the slash command `/harvest` — which invokes a Harvest skill. That skill reads the copied material with models from two different labs, reports back what is useful, and saves the source into a notes store. The post states that a harvest never modifies LifeOS without explicit approval, and notes one side effect: while Chord is running, Shift-Command-H displaces the Home shortcut in Chrome and Finder.

## Why this is not vulnerability intelligence

There is no CVE, no vendor advisory, no affected-version statement, no proof of concept and no incident report anywhere in the source. The components named — Chord, Rex, LifeOS, Claude Code, zsh, Bun, macOS — carry no version numbers or build identifiers. The toolchain is bespoke and personal, not a distributed product with a security support lifecycle. Any claim about which versions are "affected" would be invented, so none is made here. The supplied risk scoring (technical 0/100, informational severity, on the grounds that no vulnerability records are linked) is consistent with the content.

## Security-relevant properties of the design

The value of the post is architectural. Read as a design description, it surfaces several properties that matter to anyone building clipboard-to-agent pipelines.

### Clipboard content enters the prompt as data with no provenance

The pipeline takes whatever is on the pasteboard — a URL, free text, or a set of files selected in Finder — and interpolates it into a prompt of the form `/ha ${what}`. That is a prompt-injection surface by construction. Text a user copies from a web page, an email or a document carries no trust label once it reaches the model, and the receiving agent has file access and tooling. The article does not discuss injection resistance, permission scoping for the Harvest skill, or sandboxing. It does describe a human-approval gate before LifeOS is modified — a meaningful control, but one that governs persistence rather than interpretation.

### The concealed-type check is a convention, not a classifier

The published snippet from `actions/lib/clipboard.ts` refuses to proceed when the pasteboard types include `org.nspasteboard.ConcealedType`, returning a message that the clipboard holds a password. It also refuses when the trimmed payload is empty. The NSPasteboard concealed-type convention is only honored by password managers that choose to set it. Secrets copied from a plaintext file, a token lifted out of a web console, a `.env` file selected in Finder, or anything routed through an intermediary that rewrites the pasteboard will not carry the flag. The post itself acknowledges the stakes by observing that without the check a harvest would have written the password into the notes store — which confirms that clipboard contents are persisted and, per the multi-lab description, forwarded to external inference providers.

### Data egress spans more than one provider

The Harvest skill sends copied material to models from two different labs. The source gives no retention terms, no redaction step, and no detail on how the notes store is protected. That is a data-flow consideration rather than a flaw, but it is the kind of detail that determines real-world exposure when the same pattern is adopted inside an organization.

### File selections are passed as strings

When the pasteboard holds files, the code joins the file paths with newlines instead of reading file contents. Paths are strings that can be influenced by whoever produced the file — a downloaded file can carry a crafted name — and in the shown code they are interpolated into the prompt without quoting or escaping beyond trimming.

### The execution chain is long and locally trusted

A single keypress reaches a global-hotkey app, a terminal emulator, a zsh alias, a Bun-run TypeScript entry point and an AI CLI. Each hop is an execution primitive. The alias target comes from the user's own `.zshrc`, so the primary integrity dependency is local shell configuration; the article describes no integrity verification of `lifeos.ts` or of the LifeOS prompt files.

### Shortcut shadowing is a usability note, not a weakness

Shift-Command-H overriding Home in Chrome and Finder while Chord runs is an availability and muscle-memory side effect. Nothing in the source supports framing it as a phishing or UI-hijacking issue, and it is mentioned only for completeness.

## Where the design does hold up

The workflow includes a genuine baseline control set: refusal on concealed pasteboard types, refusal on empty or non-text payloads, a human approval step before the agent alters the operating environment, and reuse of a single code path for both shortcuts, which limits the number of places clipboard handling has to be reviewed. The gap is not carelessness — it is the boundary of what a pasteboard type flag can express.

## What the post leaves unsaid

The source is silent on prompt-injection defenses for clipboard-derived content, on scoping the Harvest skill's filesystem and network permissions, on redaction or classification before text reaches external providers, on integrity checks for the alias target, and on secrets that never receive a concealed type. A hardened variant of the same design would treat clipboard text as hostile data rather than instructions, require confirmation for any write or network action, and extend secret detection past the pasteboard flag to content-based inspection.

## Bottom line

This is a tutorial about a personal AI-launch workflow, and it does not warrant vulnerability tracking, detection content or patching action. It earns a place in the reading pile because it shows, in unusually concrete form, both a reasonable baseline for clipboard-to-agent plumbing and the residual risk that survives it: unmarked secrets, injection through copied text, and multi-provider egress.

[Full story](https://bolbolabadi.ir/en/news-article.php?slug=two-hotkeys-one-trust-boundary-what-a-personal-clipboard-to-ai-l-182920)

#macOS #AI_agents #prompt_injection #clipboard_security #AI_productivity #agent_security