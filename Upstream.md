## Origin

```text
jellyfin/jellyfin-androidtv  (upstream, GPL-2.0)
        │
        └── forked at 7ec47a0 (2026-10-29)
                │
                └── Velella  (miracle091/velella, branch velella/main)
```

| | |
|---|---|
| Project | Jellyfin for Android TV |
| Repository | <https://github.com/jellyfin/jellyfin-androidtv> |
| License | GPL-2.0 |
| Fork point | `7ec47a0014b8ac8bac56d66ed75cbe442706f0ce` (2026-10-29), tag `upstream-fork-point` |

Upstream's full history and authorship are kept. Copyright stays with the Jellyfin contributors; see the
[contributors page](https://github.com/jellyfin/jellyfin-androidtv/graphs/contributors).

## How the fork follows upstream

- Upstream is not merged. When an upstream fix helps Velella, it is adapted by hand to Velella's code and committed with
  the upstream issue or pull request number in the changelog (for example "upstream #5938").
- Velella changes, rewrites or removes upstream code when its goals need it; staying close to upstream is not a goal.
- The code namespace `org.jellyfin.androidtv` stays, so the code keeps its package names.
- Upstream's translations stay as they were at the fork point.

## Viewing the changes

```sh
git remote add upstream https://github.com/jellyfin/jellyfin-androidtv.git
git fetch upstream --tags

# Everything Velella changed since the fork point
git diff upstream-fork-point...velella/main

# File statistics only
git diff --stat upstream-fork-point...velella/main

# Velella's own commits
git log --oneline upstream-fork-point..velella/main
```

Every commit after the fork point is prefixed `velella:`. The changes are summarised per release in the
[changelog](https://github.com/miracle091/velella/blob/velella/main/CHANGELOG.md).

## Name and branding

Velella has its own name and logo so that it is not mistaken for the official app, following Jellyfin's
[branding guidelines](https://jellyfin.org/docs/general/contributing/branding). It describes itself as "a Jellyfin
client". It is not affiliated with or endorsed by the Jellyfin project, which does not support it.
