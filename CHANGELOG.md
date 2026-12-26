# Changelog

## 0.1.4

- Security: more commands with a password are not remembered: `curl -u`, `net user`, `redis-cli -a`, `docker login -p`, `sqlcmd -P`, `plink -pw`, `ldapsearch -w`, `smbclient -U` and others, the keys of GitHub, GitLab, Slack and AWS, and an address with a password that isn't the first of the command.

## 0.1.2

- A space typed right after the prompt of `cmd` counts as part of the command.

## 0.1.1

- `TypedLine.new()`: without it, a program could not make one.

## 0.1.0

The first version: a command history, the line being typed read off a terminal, the folder that prompts and titles name.
