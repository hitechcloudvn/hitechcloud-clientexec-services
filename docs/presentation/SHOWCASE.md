<p align="center"><img src="images/banner-en.png" alt="HiTechCloud Managed Services for ClientExec"></p>

# HiTechCloud Managed Services for ClientExec: showcase

**English** · [Tiếng Việt](SHOWCASE.vi.md) · [Back to README](../../README.md)

ClientExec server plugin that sells HiTechCloud Managed Services from your own store.

Download: [PowerPoint](hitechcloud-clientexec-services-en.pptx) · [PDF](hitechcloud-clientexec-services-en.pdf)

## Kubernetes, databases, CDN and IPs in your catalog

| Before | With this project |
| --- | --- |
| Managed services are quoted and opened by hand, one at a time | Create places the order and pays it from your credit |
| A failed payment can turn into a second order | The service ID is stored first; PayUpstreamInvoice settles it later |
| Trying a new integration means paying for real services | A yes/no switch sends every call to the OTE sandbox |

## What the ClientExec plugin does

<img src="images/features-en.png" alt="Create from ClientExec; What you can sell; Renewal by action; Pay an open invoice; Explicit suspension; Upgrade and delete">

## From paid invoice to a managed service

<img src="images/flow-en.png" alt="Create → Order and store ID → Credit payment → Later renewals">

## What the plugin is made of

| Part | What it does |
| --- | --- |
| PluginHitechcloudservices.php | Plugin class of the Managed & Network Services group |
| Server settings | Encrypted API token, OTE sandbox switch, pay with credit, test connection |
| Package settings | HiTechCloud product id, billing cycle, config options JSON, suspension mode |
| hitechcloud-clientexec-core | BaseServerPlugin with all the logic, bundled in vendor/ |

## Install on ClientExec

1. Extract the release zip into plugins/server/
2. Add a server with this plugin, token and OTE sandbox on
3. Set the HiTechCloud product id and cycle in each product

```bash
cd /path/to/clientexec
unzip hitechcloud-clientexec-services-vX.Y.Z.zip \
  -d plugins/server/

# Settings > Products > Servers > add server
#   plugin: HiTechCloud Managed & Network Services
#   API token: hbuat_...
#   OTE sandbox: yes
```

## Check these before you sell

- **Not run in a real ClientExec yet.** No licence was available. API calls ran on OTE; the ClientExec side has unit tests with stubs. Try staging first
- **Renewal is not automatic.** ClientExec has no renewal hook for server plugins: run RenewUpstream or automate it
- **No product import.** Products are created by hand: ClientExec documents no API for that. Needs ClientExec 6.x and PHP 8.1+
- **No suspend in the API.** The HiTechCloud service keeps running and stays billed to you, even when ClientExec shows it as suspended

## Deck preview

[<img src="images/deck-en.png" alt="Deck preview">](hitechcloud-clientexec-services-en.pdf)
