# Contributing

## The canon is closed — the systems are open

Narrative files (`canon/`, `lore/`) are authored by Moosa Alzaabi alone. Pull requests that rewrite canon or lore are closed without review. Corrections of fact (a wrong date, a broken link) are welcome.

## Systems and code

1. One folder per skill, with a `SKILL.md` and YAML frontmatter (`name:` matches the folder).
2. Plain standard-library tooling where possible.
3. Every skill must run its tests offline: `python3 -m unittest discover -s tests -v`. A test that needs the network is a bug.
4. If a skill can take a consequential action, it must ask first, every time, and carry that rule in its `SKILL.md`.
5. Small, focused pull requests against `main`. Say what changed and why.

## License

Code contributions are MIT. Narrative text remains © Moosa Alzaabi.
