# billgen-dist

Build artifacts for the A V Enterprises invoice desktop app.

Each release carries exactly two files:

| File | What it is |
|---|---|
| `version.txt` | the published version, e.g. `0.1.0` |
| `billgen-app.zip` | the app payload, ~236 KB |

Installed laptops check
`releases/latest/download/version.txt` at launch and update themselves.
The asset names are fixed — that redirect keys on them.

There is no source code here. Nothing in this repository is
user-editable; it is published by a script.
