# CLAUDE.md

Guidance for AI assistants (Claude Code and others) working in this repository.

## What this repository is

This is a **GitHub special profile repository**. Because the repo name
(`edsoncame/edsoncame`) matches the account name, GitHub renders this repo's
`README.md` at the top of the user's profile page (`github.com/edsoncame`).

It is **not** a software project: there is no application code, build system,
package manifest, tests, or CI. The entire deliverable is the rendered Markdown
of `README.md`.

## Repository structure

```
.
├── README.md     # The profile page content (the only meaningful file)
└── CLAUDE.md     # This file
```

- `README.md` — Markdown shown on the GitHub profile. Keep it short, accurate,
  and link-correct. It currently introduces Edson Campaña Meléndez (CEO &
  Founder at Securex) with contact links.

## Conventions

- **Content scope.** Keep the README focused on a personal/professional profile:
  a brief bio, role, location, and contact/links. Avoid bloat (badges walls,
  auto-generated stats) unless the user explicitly asks for them.
- **Tone & accuracy.** This represents a real person and company publicly. Do
  not invent facts, credentials, projects, or links. Only state what the user
  confirms or what is already present in the repo.
- **Links.** Use full `https://` URLs and `mailto:` for email. Verify any link
  text matches its target before changing it.
- **Markdown style.** GitHub-flavored Markdown. Plain headings, standard link
  syntax, sparing use of emoji (consistent with the existing single-flag style).
- **Language.** Content is in English. Keep it that way unless asked otherwise.

## Development workflow

There is nothing to build, run, or test. Changes are edits to Markdown.

1. Edit `README.md` (or this file).
2. Preview the rendered Markdown mentally or with a Markdown previewer — there is
   no local server.
3. Commit with a clear, descriptive message.
4. Push and open a pull request for review.

### Git / branch rules

- The default branch is `main`.
- Do all work on the feature branch you were assigned; create it locally if it
  does not exist. **Never push directly to `main`** without explicit permission.
- Push with `git push -u origin <branch-name>`.
- After pushing, open a **draft** pull request for the branch if one does not
  already exist.

## Notes for future updates

If this repository ever gains real code (e.g., a personal site or a generator
for the README), update this file to document the new structure, dependencies,
build commands, and test/lint workflows. Until then, treat changes as
content/copy edits to a public profile.
