# battosai

battosai is a coding agent that runs on your machine. It is made by Sosuke.

This repository is where bugs and feature requests for battosai are tracked. The source code is not published here.

## Reporting a bug

The quickest way is from battosai itself:

- in the terminal, type `/bug`;
- from the command line, run `battosai bug`;
- in the web or phone remote, open the menu and choose **Report a bug**.

battosai shows you the exact report before anything is sent. You can edit it or cancel. You can also [open an issue here](../../issues/new/choose) by hand.

## Automatic error reports

When battosai hits an error it did not expect, it can report it for you. The first time this happens, it asks whether to send reports **always**, **this time only**, or **never**, and remembers your answer. You can change it later in Settings or with `battosai config set reports.auto ask|always|never`.

An automatic report opens or updates a public issue in this repository, labelled `auto-report`. It contains:

- the battosai version, operating system and architecture;
- the kind of error and where in battosai it happened (function names and line numbers in battosai's own code);
- a short signature, so the same error from many people lands on one issue.

It never contains your prompts, model output, file contents, file paths, command lines, environment variables, API keys, account names or IP-derived location. If a report would include anything battosai cannot classify as safe, that part is dropped.

## Security issues

Do not report security problems in a public issue. Use [private vulnerability reporting](../../security/advisories/new) instead.
