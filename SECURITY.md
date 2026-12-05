# Security

Report security issues privately through the repo's **Security** tab
(**Report a vulnerability**) or by email to
Jackson.Russell@student.uts.edu.au, not as a public issue. That includes
anything that stops the robot from stopping.

The operator WebSocket and the research API have no auth. Keep them on the robot's network.

## Installs and CI

Installs skip releases under a week old (`uv.toml`), a day for pnpm. A robot's CI installs from
its `pnpm-lock.yaml` once it has one. Actions are pinned by SHA and release tags can't move.
