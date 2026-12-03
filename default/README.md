# default

This namespace contains the general-purpose user-facing workloads for the homelab. These apps are deployed as
regular services in the cluster and live under a single namespace for simpler ingress and shared infrastructure.

Current workloads in this namespace include:

* [audiobookshelf](audiobookshelf/)
* [calibre](calibre/)
* [codeserver](codeserver/)
* [etherpad](etherpad/)
* [external-services](external-services/)
* [gateway](gateway/)
* [grimmory](grimmory/)
* [homepage](homepage/)
* [immich](immich/)
* [linkwarden](linkwarden/)
* [mangayomi-server](mangayomi-server/)
* [mangayomi-sync-server](mangayomi-sync-server/)
* [navidrome](navidrome/)
* [ollama](ollama/)
* [ownfoil](ownfoil/) (temporarily paused until its required Vault entries are restored)
* [prowlarr](prowlarr/)
* [qbittorrent](qbittorrent/)
* [romm](romm/)
* [shelfmark](shelfmark/)
* [tautulli](tautulli/)
* [uptime-kuma](uptime-kuma/)
* [vaultwarden](vaultwarden/)

This area is intentionally broad; individual subdirectories hold the Kubernetes manifests for each workload and any
associated configuration. Most workloads use the [bjw-s app-template](https://bjw-s-labs.github.io/helm-charts/)
chart (v5), which gives each app its own ServiceAccount and does not mount an API token.

## Native OIDC

Authentik uses per-provider issuer URLs in the form
`https://auth.homelab.heyser.xyz/application/o/<app-slug>/`. Homepage and Linkwarden read their client credentials
from Vault through ExternalSecrets. Populate the required Vault entries before reconciling the OIDC-enabled manifests;
the Homepage OIDC Secret is required by its Deployment.

Audiobookshelf, Grimmory, Immich, and Shelfmark need their OIDC settings completed in each app's admin UI. Use the
issuer URL above, the client details from the indicated Vault path, and the scopes `openid`, `profile`, and `email`.
Keep local authentication available until an OIDC login has been verified.

* **Audiobookshelf:** Vault path `audiobookshelfOidc`; callbacks
  `https://audiobookshelf.homelab.heyser.xyz/auth/openid/callback` and
  `https://audiobookshelf.homelab.heyser.xyz/auth/openid/mobile-redirect`.
* **Grimmory:** Vault path `grimmoryOidc`; public client with PKCE, so it uses a client ID and no client secret.
  Callback: `https://grimmory.homelab.heyser.xyz/oauth2-callback`. Its workload sets
  `OIDC_ALLOW_UNSAFE_HOSTS=true` so Grimmory can reach the trusted private-network Authentik issuer; this relaxes
  outbound SSRF filtering for OIDC requests.
* **Immich:** Vault path `immichOidc`; callbacks `app.immich:///oauth-callback`,
  `https://immich.homelab.heyser.xyz/auth/login`, and
  `https://immich.homelab.heyser.xyz/user-settings`.
* **Shelfmark:** Vault path `shelfmarkOidc`; callback
  `https://shelfmark.homelab.heyser.xyz/api/auth/oidc/callback`.
