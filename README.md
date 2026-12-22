# cotor

Temporary directory cleanup tool: cotor removes stale scratch files safely, with rules about age, ownership and use.

## The dangerous one liner

The usual answer is a `find` command with `-delete`, copied from memory into a scheduled job. It removes sockets that running services need, follows a mistake in a variable into the wrong directory and deletes a file that a long job created last week and is still writing. cotor is the cautious version.

## Usage

```sh
cotor /tmp/builds --older 3d
cotor --config sweep.toml --apply
```

Without `--apply` it only reports.

## Safety rules

- Files open by any process are skipped.
- Sockets, pipes and device nodes are never removed.
- Symbolic links are removed as links and never followed.
- Mount points are not crossed.
- A short list of paths such as the root and home directories is refused outright.

## Deciding age

Access time is unreliable on many systems because it is disabled for performance. cotor uses the newest of modification and change times, and treats a directory as young if anything inside it is young. An extracted archive keeps old modification times from its source, which is why change time is consulted: it reflects when the file arrived here.

## Races

In a shared directory another user can swap a folder for a link between the check and the removal. Deletion walks the tree using directory file descriptors and refuses to follow links at every step, so the swap cannot redirect it.

## Quarantine

`--quarantine 7d` moves items to a holding area instead of deleting them, preserving their original paths, and purges them after the period. `cotor restore` brings something back. This costs disk space, which may be the thing you were short of.

## Configuration

Rules may be set per subdirectory, with patterns to always keep. The first matching rule applies, and `--explain` shows which one decided a given file.

## Reporting

The summary gives counts and bytes reclaimed, and lists what was skipped and why. A file that is skipped as open for many runs in a row is highlighted, since it often belongs to a stuck process.

## Exit status

0 on success, 1 if some removals failed, 2 for a refused or invalid target.

## Installing

One script and Python 3.9, scheduled by whatever you already use.

## Empty directories

Folders left empty by a run are removed only if they are themselves old enough, so a job that has just created its working directory does not find it gone. `--keep-dirs` leaves the structure in place entirely.

## Logging

Every removal is written with its size, age and the rule responsible. When someone asks where their file went, that log answers, and it is the reason to keep it for longer than the files themselves lived.

## Testing rules

Create a scratch tree, set the clock forward with `--now` and read the plan. No real deletion is needed to see what a month would do.

## Network storage

On shared mounts other hosts may hold files open where this machine cannot see them. Use a longer age there and prefer quarantine.

## Full disks

`--until-free 10G` removes the oldest eligible items only until that much space is available and then stops. This keeps recent caches warm while still relieving pressure.
