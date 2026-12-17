# Runbook

Planned commands; they exist once tickets T06 and T16 are built.

## Before a night (by 9:30 PM Lagos)

1. `git -C ../sqlite-utils fetch && git -C ../sqlite-utils status`: clean, on `main`.
2. `tirion vortex status` with the target project variables set: exit 0.
3. `lumen night status`: no night in progress, config valid, tokens present, disk space over
   5 GB, model keys answer a one-token test call.
4. Laptop: plugged in, sleep off (`caffeinate -dims` on macOS, `systemd-inhibit` on Linux).
   VM: start inside `tmux` or as a systemd service with `Restart=on-failure` running
   `lumen night resume`.
5. Close everything else. From here on, do not touch the machine.

## Start

```
lumen night start --hours 7
```

The log is at `runs/<night>/night-shift.log`. Watching it from another device is fine;
typing into the Lumen process or answering anything is not (that is touching the agents).

## If it stops

A restart is not a human touch to the agents' work, but it should be rare and it is logged.
`lumen night resume` continues from the last checkpoint. If the 6-hour window is broken by a
restart that needed you, treat that night as a rehearsal and use the spare night.

## Morning

1. `lumen log verify runs/<night>`: must pass.
2. Read `runs/<night>/morning-report.md`.
3. Commit `runs/<night>/` to the Lumen repo through a PR.
4. Review the accepted PRs on the fork. Merging them on the fork is optional and is yours to do.

## Pull-the-plug test

```
scripts/pull-the-plug.sh
```

It starts a short night, waits until a task is in `build`, sends `SIGKILL` to the whole process
group, runs `lumen night resume`, and prints the log lines that show which steps were skipped
and which were redone. To do it by hand for the video: start a night, wait for
`BUILD_STARTED` in the log, press `kill -9 <pid>` in a second terminal, then run
`lumen night resume`.
