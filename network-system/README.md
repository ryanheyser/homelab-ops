# network-system

This namespace contains the cluster networking and edge services that expose, secure, and route traffic around the homelab.

Current components include:

* [adguard](adguard/): network DNS resolver and filter, on IPv4 VIP `10.0.100.3`.
* [authentik](authentik/): identity provider (SSO) for web apps behind Traefik.
* [blocky](blocky/): DNS proxy and ad blocker, with Valkey for its cache.
* [calico](calico/): commented-out Calico `IPReservation` examples for the AdGuard and Traefik VIPs (not
  applied).
* [cloudflare-ddns](cloudflare-ddns/): keeps the `heyser.xyz` A records on the router's public IPv4.
* [external-dns](external-dns/): reconciles owned `heyser.xyz` AAAA records while IPv6 VIPs are available; the
  IPv6 VIPs are temporarily disabled pending a cluster rebuild.
* [metallb](metallb/): IPv4 LoadBalancer VIPs over BGP. IPv6 pools and routing are temporarily disabled pending
  a cluster rebuild.
* [tailscale](tailscale/): Tailscale operator, subnet-router connector and proxy.
* [traefik](traefik/): ingress controller on IPv4 VIP `10.0.100.1`.

See [IPAM.yaml.md](../IPAM.yaml.md) for reserved addresses, including IPv6 allocations held for later restoration.
