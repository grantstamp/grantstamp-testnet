# Grantstamp test network

The project's test network: test registries, their witness, their Bitcoin anchors and their mirrors. It is where each release runs on real infrastructure before production.

Nothing here is the real network. Every part is the project's own, so none of it counts as independent. No client reads it unless it is told to. What runs for real is on the [status page](https://grantstamp.io/status.html).

## What runs

| Registry | Address | Mirror |
| --- | --- | --- |
| test-a | https://grantstamp-test-a.onrender.com | https://grantstamp.github.io/grantstamp-testnet/test-a |
| test-b | https://grantstamp-test-b.onrender.com | https://grantstamp.github.io/grantstamp-testnet/test-b |

- Each registry runs a staging build of [Grantstamp](https://github.com/grantstamp/grantstamp), on a free plan, with a database of its own.
- `.github/workflows/tick.yml` runs every 30 minutes. It witnesses each log, hands each registry new Bitcoin headers, anchors each log to Bitcoin once an hour, and publishes a mirror of each.
- `policies/` pins each log's key and its witness. The witness keeps what it last cosigned on the `witness-state-*` branches, and the anchors are on the `anchors-*` branches.

## Do not rely on it

A test registry can be wiped at any time, with everything registered there. Register real work at [registry.grantstamp.io](https://registry.grantstamp.io).

## Licence

Apache-2.0, as the rest of the project.
