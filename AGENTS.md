# AGENTS.md

This is a StartOS service-package repository — it builds a `.s9pk` for StartOS.

Develop it inside a StartOS packaging workspace created by `start-cli s9pk init-workspace`,
which provides the packaging guide and agent context one level up. If you're reading this in a
bare clone with no workspace, the full guide is at <https://docs.start9.com/packaging>.

## This repo

- **Don't mirror a change between this package and ASICSeer without checking which upstream it lands on.** ASICSeer's ckpool has no solo mode (`ckpool -B`).
- **Don't reintroduce `--platform=linux/amd64` on the `Dockerfile`'s builder stage**: it puts amd64 binaries in the aarch64 image.
- **`main` never throws for a user-fixable problem** — return the failing `mining` health check instead; a thrown `main` crash-loops and leaks a mount set every cycle.
