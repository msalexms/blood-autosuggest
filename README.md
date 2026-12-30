<p align="center"><img src=".github/header.svg" alt="blood-autosuggest: Commands typed before, suggested again" width="100%"></p>

# blood-autosuggest

[![CI](https://github.com/msalexms/blood-autosuggest/actions/workflows/test.yml/badge.svg?branch=main)](https://github.com/msalexms/blood-autosuggest/actions/workflows/test.yml) [![Release](https://img.shields.io/github/v/release/msalexms/blood-autosuggest?color=d3202f)](https://github.com/msalexms/blood-autosuggest/releases) ![Blood 0.0.26](https://img.shields.io/badge/Blood-0.0.26-d3202f) ![Platforms](https://img.shields.io/badge/platform-Linux%20%7C%20Windows-grey) [![Licence: MIT](https://img.shields.io/badge/licence-MIT-grey)](LICENSE)
[![BloodPkg](https://bloodpkg.org/badge/msalexms/blood-autosuggest.svg)](https://bloodpkg.org/pkg/msalexms/blood-autosuggest/)

**Suggests commands typed before, for terminals written in Blood.**

Like zsh-autosuggestions or PSReadLine, but in the terminal and not in the shell: the rest of a command in grey after the cursor, taken with Tab or →. What is being typed is read off the screen, so it works in any shell, also over SSH, with nothing installed there. It does no I/O: you keep the history and draw the text.

## Features

- A history by place: first the commands of the same machine, then those of others with the same kind of shell.
- Leaves out what may carry a password or a key, and what starts with a space.
- A password is never seen: it isn't echoed, so it isn't on the screen.
- Knows the usual prompts of bash, PowerShell, cmd, starship and others, and learns the rest when typing starts.
- Right on slow connections: what was typed and is not echoed yet counts.
- Steps aside when the shell already suggests something (PSReadLine, fish, zsh), and lets Tab take that too.
- The folder that a prompt or a window title names.

## Install

Requires Blood 0.0.26. With Blood 0.0.23, use [`v0.1.5`](https://github.com/msalexms/blood-autosuggest/tree/v0.1.5); with Blood 0.0.19, [`v0.1.4`](https://github.com/msalexms/blood-autosuggest/tree/v0.1.4). Blood is pre-alpha, so expect this library to change with it.

In your `package.blood`:

```blood
deps: [
    Dep { name: "autosuggest", source: .Git { url: "https://github.com/msalexms/blood-autosuggest", tag: "v0.1.6" } }
]
```

Then run `blood pkg lock`.

## Quick start

```blood
let history = autosuggest.History.parse(text_of_the_file)
let typed = autosuggest.TypedLine.new()       // one per terminal

// When drawing, with the snapshot of a `vt.Terminal`:
if autosuggest.read_line(snapshot) is .Some(line) && typed.lookup(line) is .Some(found) {
    if history.suggest("posix:ana@web", found.0) is .Some(command) {
        // command[found.0.len()..] goes in grey after the cursor, in `found.1` cells at most
    }
}

// When a key is pressed, before the shell gets it:
match typed.key(line, suggestion, true, false, .Tab, now_ns) {
    .Pass => {}                              // send the key as always
    .Type(rest) => {}                        // send this text in its place
    .PressRight => {}                        // send → in its place
    .Entered(command) => {                   // send it, and remember the command
        if history.record("posix:ana@web", command) {
            // add autosuggest.line_of("posix:ana@web", command) to the file
        }
    }
}
```

## API

| API | What it does |
| --- | --- |
| `History.parse(text)`, `History.text()` | From and to one `place<TAB>command` per line, oldest first |
| `History.record(place, command)` | Remembers a command; false when it leaves it out |
| `History.suggest(place, typed)` | The last command that goes on from `typed` |
| `line_of(place, command)` | The line to add at the end of the file |
| `may_hold_a_secret(command)` | Whether a command may carry a password or a key |
| `read_line(snapshot)` | The line of the cursor, joined if it wraps |
| `TypedLine.new()` | The line of a terminal, one for each |
| `TypedLine.lookup(line)` | What is typed, and the cells there are for a suggestion |
| `TypedLine.key(...)` | What to do with a key: `Pass`, `Type`, `PressRight` or `Entered` |
| `TypedLine.on_screen(line)`, `TypedLine.forget()` | The command on the screen; start over |
| `is_prompt_line(line)` | Whether a line starts with a prompt |
| `cwd_from_prompt(line)`, `cwd_from_title(title)` | The folder that they name |

A place is `family:name`, such as `posix:ana@web` or `powershell:local`. Commands are only offered within a family, whose shells speak the same language.

## Platforms

Linux and Windows. It is plain Blood with no calls to the system; CI runs the tests on Linux.

## Limits

- It looks for secrets by words such as `token` or `passw`, so it leaves out some harmless commands, and a secret with no sign of it is kept.
- It suggests commands from the start of what is typed; it doesn't search in the middle.
- A prompt that ends in none of the usual characters isn't learnt, and there are no suggestions in it.
- At most 5000 commands, of 2 to 1000 bytes.

## Development

```sh
blood test
```

## Related

- [blood-termstream](https://github.com/msalexms/blood-termstream): plain text and other uses of what a terminal prints.
- [blood-snippets](https://github.com/msalexms/blood-snippets): saved commands with gaps to fill.

## Licence

MIT, see [LICENSE](LICENSE).
