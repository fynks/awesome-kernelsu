# Contributing to Awesome KernelSU

New tools, maintained device kernels, forks, metamodules, and documentation fixes are all welcome. This page covers what we take, what we don't, and how to send it.

## Table of Contents

- [Contributing Guidelines](#contributing-guidelines)
- [Resource Quality Standards](#resource-quality-standards)
- [How to Submit](#how-to-submit)
- [Review Process](#review-process)
- [Maintenance](#maintenance)

## Contributing Guidelines

### What to contribute

- **Official resources**: new KernelSU tools, documentation, or announcements
- **Derivatives**: forks such as KernelSU-Next, SukiSU Nova, BakaSU, and RKSU
- **Metamodules**: mounting implementations for the metamodule system
- **Tools**: development tools, builders, or utilities for KernelSU
- **Documentation**: tutorials, guides, and educational content
- **Community resources**: forums, group chats, and discussion platforms
- **Related projects**: anything that works with KernelSU

### What we don't accept

- **Dead projects**: nothing updated in the last 6 months
- **Malware**: anything that could harm users or devices
- **Ads**: pure promotion with no educational value
- **Duplicates**: already listed in the same section
- **Broken links**: dead or redirecting URLs
- **Low-effort entries**: poorly documented or unreliable projects

## Resource Quality Standards

Each entry needs:

1. **A descriptive name**
2. **A working link** to the official source
3. **A one-line description** of what it does
4. **Activity signals** where they apply: stars, downloads, release cadence

### Format

```markdown
- [**Resource Name**](https://github.com/user/repo) - Clear description of what it does
```

### Versions

Do not hardcode a version number in prose. A [shields.io](https://shields.io) release badge tracks it on its own:

```markdown
[![Release](https://img.shields.io/github/v/release/user/repo?style=flat-square)](https://github.com/user/repo/releases)
```

Use `github/v/pre-release` for projects that only tag pre-releases, and `github/last-commit` for projects with no releases at all. Historical references such as "since the 3.0 line" are fine — they date a change, not a current version.

### Link order

1. Official GitHub repository
2. Official project website
3. Official documentation
4. Trusted community mirrors, as a last resort

## How to Submit

### 1. Fork and branch

```bash
git clone https://github.com/your-username/awesome-kernelsu.git
cd awesome-kernelsu
git checkout -b add-new-resource
```

### 2. Add your entry

1. Find the right section in `README.md`.
2. Follow the format above and keep subsections in alphabetical order.
3. Confirm the link points at an official source.

### 3. Test it

- Open every link you touched.
- Check the description matches what the project does.
- Install it and confirm it works with KernelSU.

### 4. Open the PR

```bash
git add README.md
git commit -m "Add [Resource Name] to [Section Name]"
git push origin add-new-resource
```

Title it `Add [Resource Name] to [Section]`. In the description, say what the resource does, why it belongs on the list, and how you tested it.

## Review Process

We check that the resource works, is maintained and documented, adds something the list does not already cover, and follows the format above.

- **First review**: within 48 hours
- **Changes requested**: expect specific feedback
- **Merge**: usually within 24 hours of approval

## Maintenance

We sweep the list for dead links, abandoned projects, stale descriptions, and sections worth splitting.

Release badges mean a new version needs no edit. What does need one is a status change: a project renamed, archived, or replaced by a successor.

Found a broken link, an outdated entry, or a missing resource? [Open an issue](https://github.com/fynks/awesome-kernelsu/issues) or send a PR.

### Keeping it current

1. Watch the projects you rely on and PR fixes when they change.
2. Suggest high-quality resources the list is missing.
3. Report entries that have gone stale or low-quality.

## Special Considerations

### Derivatives

When adding a fork, say how it differs from official KernelSU, which kernels and installation modes it supports, and what it does that upstream does not. Confirm it is actively developed.

### Documentation

Guides must match current KernelSU behaviour, say who they are for (beginner or advanced), and carry complete steps.

## Questions?

Check the [issues](https://github.com/fynks/awesome-kernelsu/issues) first, then past PRs, then ask in the [KernelSU group](https://t.me/KernelSU_group). Open a new issue for anything unresolved.

---

Thanks for keeping the list accurate.
