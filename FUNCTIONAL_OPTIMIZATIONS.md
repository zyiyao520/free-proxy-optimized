# Functional optimization roadmap

## Implemented in this iteration

### Stability-aware smart node selection

The smart routing policy now combines:

- measured tunnel latency;
- advertised bandwidth;
- current VPN Gate session load;
- observed probe success/failure history;
- a capped penalty for consecutive failures.

The observed reliability score also acts as a confidence multiplier on the
performance score. This prevents attractive provider metadata from hiding a
substantial failure history. A Bayesian prior avoids over-ranking a node after
only one successful probe. Repeatedly failing nodes are deprioritized, while
the capped penalty still lets
a recovered node return after its cooldown expires.

## Deferred functional work

The following changes require a larger runtime refactor and are deliberately not
mixed into this tested incremental change:

1. OpenVPN Management Unix socket integration.
2. Explicit tunnel lifecycle state machine.
3. Active/standby tunnels with Linux network namespace isolation.
4. Connection draining during tunnel rotation.
5. Privileged integration and fault-injection test expansion.

Security hardening is intentionally excluded from this iteration.
