# home-router

Tooling and container images for a Fedora CoreOS home router whose services all run as podman containers
(Quadlet). Site-specific configuration lives in a separate config repo.

- `router/` — router image: nftables, dhcpcd (WAN DHCPv4 + DHCPv6 prefix delegation), dnsmasq (LAN DHCP, IPv6 RA, DNS).
  It holds no config; everything is mounted from the host at `/etc/router/`.
  `firewall-up` brings the data plane up fail-closed: WAN interface, then nftables, then IP forwarding.
- `unifi/init-mongo.sh` — MongoDB init script for the UniFi Network Application (from the linuxserver README).
- `toolbox/` — deploy toolbox image (butane, coreos-installer, nft, shellcheck, ssh).
- `hr` — deploy tool, run inside the toolbox: `check`, `ignition`, `deploy`.
- `tb` — runs `hr` in the toolbox on a Mac via colima (containerd runtime).
- `soak` — stability soak test (Python stdlib, Linux or macOS). `soak run` on a client whose only uplink is the router
  probes the router, three internet hosts and dnsmasq every second; `soak report` summarizes loss, latency and
  outages, and pulls the router's own evidence (unit restarts, link/driver errors, WAN DHCP events, FCOS updates).

## Usage

From the config repo:

```sh
../home-router/tb check      # lint scripts, Butane, nftables ruleset
../home-router/tb ignition   # render butane/*.bu -> build/*.ign
../home-router/tb deploy     # build/pull all images for linux/amd64 on the Mac, load them on the router over SSH,
                             # install config + Quadlets, restart (the router never pulls)
```

The two repos are expected side by side: `home-router` (this repo) and the config repo.
The config repo layout is documented at the top of `hr`.

Images are published to `us-docker.pkg.dev/jodydadescott-images/containers/` (public pull).
