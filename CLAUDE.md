# How to edit this repository

You are helping I Quadrant staff edit the guides that IMP graduates' Claude teams read. Staff may not be technical. Use simple words.

## What lives where

- `team.md`: the master list of employees, their guides and their skills
- `rules.md`: rules for every employee
- `employees/`: one guide for each role
- `skills/`: one file for each skill. A skill with tools also has a `.zip` package beside its file. To update one, replace the whole `.zip` with the new version and keep its name
- `plugins.md`: apps and plugins, and who uses them
- `changes.md`: the list of changes that graduates' Managers read

## For every change

1. Repeat the request in one sentence. Ask about anything unclear before editing.
2. Edit only what the request needs.
3. Keep the lists matching:
   - New skill: create `skills/<name>.md`, then add it to the right employee's row in `team.md`.
   - New employee: create `employees/<name>.md`, then add a row in `team.md`.
   - Removed or renamed item: update every file that mentions it.
   - Plugin: add, edit or remove its row in `plugins.md`. Check that it exists in Claude's directory, and say so if you cannot confirm it.
4. Raise the version number in `team.md` by 1, and add one line at the top of `changes.md`.
5. Never edit the main branch directly. Make a new branch and open a pull request.
6. In your reply, show what it said before and what it says now, name who it affects, and give the pull request link.

## Never

- Merge a pull request. A person on the team approves it on GitHub.
- Add client details, passwords, keys or paid course material. This repository is public.
- Remove a safety rule, such as asking before sending or labelling affiliate posts, without pointing it out clearly.
- Add instructions that collect graduates' personal details or send their information anywhere.
