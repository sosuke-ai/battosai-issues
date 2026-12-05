# battosai

battosai is a coding agent that runs on your machine. It is made by Sosuke.

This repository is where bugs and feature requests for battosai are tracked. The source code is not published here.

## Reporting a bug or asking for a feature

The quickest way is from battosai itself:

- in the terminal, type `/bug`;
- from the command line, run `battosai bug`, or `battosai bug --kind enhancement` for a feature request;
- in the web or phone remote, open the menu and choose **Report a bug**;
- ask the agent in your session, for example "report this as a bug" or "file a feature request for ...". It saves a draft from the conversation and leaves out anything private. It cannot send it: you approve the exact text in battosai's approval form, or send it yourself with `battosai bug send ID`.

Nothing is filed until you approve the exact text, and what you preview is what gets posted. Mentions (`@name`), issue references (`#12`), links and HTML in your text are neutralised, and hidden characters are removed. You can edit it, send it anonymously, file it under your own GitHub account if `gh` is signed in, keep it as a draft, or cancel. When no one is at a terminal, for example in a script or a headless session, battosai only saves a draft. Review and send it later with `battosai bug drafts` and `battosai bug send ID`. There is no way to skip that confirmation.

You can also [open an issue here](../../issues/new/choose) by hand.

### From other agent tools

`battosai setup --skills` adds a small reporting skill to Claude Code, Codex, Grok and Antigravity, so you can report battosai bugs and feature requests from those tools too. Those agents can only save a draft; you send it. `battosai setup --uninstall-skills` removes it.

## Automatic error reports

When battosai hits an error it did not expect, it can report it for you. The first time this happens, it asks whether to send reports **always**, **this time only**, or **never**, and remembers your answer. You can change it later in Settings on your own computer, or with `battosai config set reports.auto ask|always|never`. Turning reports on needs your own terminal; a paired phone or another person with access cannot change it.

An automatic report opens or updates a public issue in this repository, labelled `auto-report`. It contains:

- the battosai version and commit, the Go version, the operating system and architecture, and which part of battosai sent it (terminal, daemon, remote);
- the kind of error and where in battosai it happened (function names and line numbers in battosai's own code);
- a short signature, so the same error from many people lands on one issue.

It never contains your prompts, model output, file contents, file paths, command lines, environment variables, API keys, account names or IP-derived location. If a report would include anything battosai cannot classify as safe, that part is dropped.

## Security issues

Do not report security problems in a public issue. Use [private vulnerability reporting](../../security/advisories/new) instead.
