# Diagnose a missing agent without restarting it

An operator sees an empty board after updating Neovim. They need to
distinguish plugin drift, client incompatibility and a disconnected machine
while existing sessions continue running.

## v0.1.0

Show the loaded plugin version in `:checkhealth herdr` separately from
the Herdr CLI and server checks. Verify the version with the CLI unavailable
and retain the endpoint compatibility tests for older servers.

## Next

Identify the last successful refresh for each machine and mark stale data.
Simulate one unreachable remote and one healthy local host. A remote timeout
must leave the local list usable. Provide a per-machine retry before offering
any server-wide maintenance.
