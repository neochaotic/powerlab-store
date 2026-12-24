# 0001 — Home Assistant: host network exception, no privileged mode

- **Status:** accepted
- **Date:** 2026-12-24

## Context

The store's gates (`scripts/validate.py`, `scripts/check-safety.sh`) reject `network_mode: host` for every app, because it bypasses the network namespace and lets a container sniff or spoof the host LAN.

Home Assistant cannot work without it. Its local discovery (mDNS/zeroconf, SSDP, HomeKit, Chromecast, DHCP) relies on multicast and broadcast traffic, which does not cross the Docker bridge. Upstream documents host networking as a requirement for the Container install method, and platforms that run Home Assistant on a bridge network report discovery that does not work. Upstream ended support for the Core and Supervised install methods in 2025.12, so the Container image is the only supported way to run Home Assistant next to PowerLab.

Upstream's sample compose also sets `privileged: true`. That is not required: the Bluetooth integration documents its exact needs, `NET_ADMIN` and `NET_RAW` plus a read-only mount of the host's `/run/dbus`, and USB radios only need an explicit `devices:` entry for the specific stick.

PowerLab core records the same decision for its side in [ADR-0051](https://github.com/neochaotic/powerlab/blob/main/docs/decisions/0051-home-assistant-host-network-exception.md).

## Decision

1. `homeassistant` is allowed to use `network_mode: host`. The exception is an explicit per-app allowlist (`HOST_NETWORK_ALLOWLIST` in `validate.py` and `check-safety.sh`), not a general relaxation. Every other app keeps failing the gate.
2. The app does **not** use `privileged: true`. It grants `cap_add: [NET_ADMIN, NET_RAW]` and binds `/run/dbus` read-only. `SYS_ADMIN` and `ALL` stay forbidden, as for every app.
3. No USB devices are mapped by default, because the path differs per host. Operators attach a stick through "Fork as Custom App" with its `/dev/serial/by-id/...` path.
4. The image is pinned to a version tag plus digest (`2026.12.3@sha256:...`), like every store app. PowerLab compares the installed tag with the catalog's tag, so bumping the pin in a store release is what shows the update to operators.

## Consequences

- **Positive:** discovery works, and the container no longer has full access to every host device and kernel interface.
- **Negative:** the container shares the host's network stack and can see LAN traffic. That is the trade-off Home Assistant needs; it is limited to this one app and visible in its audit notes.
- **Negative:** Linux only. Host networking does not work on Docker Desktop (macOS, Windows). The install tip says so.
- **Negative:** each new Home Assistant release needs a store PR that bumps the tag and digest, then a store release and a re-bundle in core.
- **Found in testing (2026-12-24):** `NET_ADMIN`, `NET_RAW` and the read-only `/run/dbus` bind are necessary but not sufficient for Bluetooth. The host must run BlueZ, and on hosts whose AppArmor mediates D-Bus (Ubuntu 24.04 tested) Docker's `docker-default` profile denies the container's D-Bus calls. The app now requests `security_opt: apparmor=powerlab-homeassistant`, a PowerLab-shipped profile that is `docker-default` plus D-Bus access to BlueZ only. PowerLab loads it when AppArmor is enabled and drops the option where it is not loaded, so the app never runs unconfined (core ADR-0051, decision 5). A runtime other than PowerLab must either ship the profile or drop the option.
- **Neutral:** adding another app to the allowlist requires its own ADR.

## Alternatives considered

- **Bridge network with an mDNS reflector**: covers mDNS only, not SSDP, DHCP or HomeKit, and adds a second service to maintain.
- **`macvlan` network**: gives the container its own LAN address, but needs a host-specific parent interface and subnet, which a catalog entry cannot know.
- **Keep `privileged: true`**: works, but grants far more than Home Assistant needs.

## References

- Home Assistant Container install: https://www.home-assistant.io/installation/linux#docker-compose
- Bluetooth integration requirements: https://www.home-assistant.io/integrations/bluetooth/
