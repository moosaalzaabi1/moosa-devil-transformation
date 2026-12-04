# Architecture

The Moosa Devil Transformation universe runs on a simple backbone:

```
  canon/  --(shapes)-->  lore/  --(motivates)-->  skills/  --(builds)-->  systems
     ^                                                              |
     +-------------------(every commit advances)---------------------+
```

- **canon/** is the single source of truth for the story
- **lore/** populates and complicates it
- **skills/** are narrative-code: agent skills that implement the systems the story needs
- **systems** live in the related repos (ECC, trader-skill, CraftQueue) and reference this one

The rule: a change to canon that requires no code is fine. Code that contradicts canon is not.
