# network-system

This namespace contains the cluster networking and edge services that expose, secure, and route traffic around the homelab.

Current components include:

* [adguard](adguard/): network DNS resolver and filter, on IPv4 VIP `10.0.100.3`.
* [authentik](authentik/): identity provider (SSO) for web apps behind Traefik; temporarily pinned to
  `2026.8.5` after the `2026.8.7` rollout failed readiness, pending cluster stabilization.
* [blocky](blocky/): DNS proxy and ad blocker with a Valkey cache; both are temporarily disabled pending
  the cluster rebuild.
* [calico](calico/): commented-out Calico `IPReservation` examples for the AdGuard and Traefik VIPs (not
  applied).
* [cloudflare-ddns](cloudflare-ddns/): keeps the `heyser.xyz` A records on the router's public IPv4.
* [external-dns](external-dns/): publishes `heyser.xyz` AAAA records from Traefik's IPv6 VIP. This IPv6-only
  controller is temporarily disabled pending the cluster rebuild; while disabled, existing AAAA records are not
  reconciled.
* [metallb](metallb/): IPv4 LoadBalancer VIPs over BGP. IPv6 pools and routing are temporarily disabled pending
  a cluster rebuild.
* [tailscale](tailscale/): Tailscale operator, subnet-router connector and proxy.
* [traefik](traefik/): ingress controller on IPv4 VIP `10.0.100.1`.

See [IPAM.yaml.md](../IPAM.yaml.md) for reserved addresses, including IPv6 allocations held for later restoration.
