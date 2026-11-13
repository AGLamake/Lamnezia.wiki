# Lamnezia

A self-hosted web panel for managing Amnezia VPN servers: import of servers set up in the Amnezia
app, key issuing, plans and limits, traffic statistics, support and a client portal. The panel keeps
the server files in the format of the Amnezia app, so the app keeps working with the same servers.

> Lamnezia is an independent project and is not affiliated with the Amnezia VPN team.

[Русская версия](ru-Home)

## Administration

- [Installation](Installation): requirements, one-command install, HTTPS.
- [Configuration](Configuration): every `LAMNEZIA_*` variable and the panel settings.
- [Upgrade](Upgrade): updating and releases.
- [Backup](Backup): panel backups, restoring the panel and a VPN server.
- [Security](Security): roles, two-factor login, secrets, checklist.
- [Troubleshooting](Troubleshooting): common errors and FAQ for the administrator.

## Features

- [Servers and import](Servers-and-import): adding a server, import from the Amnezia app, monitoring.
- [Protocols](Protocols): AmneziaWG 2.0, its parameters and the container.
- [Keys](Keys): issuing, showing, disabling, differences with servers.
- [Users, plans and limits](Users-plans-limits): plans, personal limits, bulk actions.
- [Registration modes](Registration-modes): invites, open registration, approval.
- [Traffic and stats](Traffic-and-stats): counting, statistics, Prometheus.
- [Support and incidents](Support-and-incidents): requests, chat, inbox, incidents.
- [Notifications](Notifications): channels, events, routing; [Webhooks](Webhooks).
- [Guides and releases](Guides-and-releases): install guides, Amnezia downloads, FAQ.
- [Client portal](Portal) and [Audit log](Audit).
- [Telegram and Discord](Messengers): linking and the bots; [Setting up the bots](Bots) from scratch.

## Development

- [Architecture](Architecture): diagrams of deployment, layers and the main flows.
- [Development](Development): local setup, checks, translations, releases.
- [Code style](Code-style): the code standard.
- [Billing plugins](Billing-plugins): connecting a payment service, the example plugin.
