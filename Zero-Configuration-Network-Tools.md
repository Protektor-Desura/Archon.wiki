# WireGuard Mesh Tools
[WireGuard](https://wireguard.com/) is an extremely simple yet fast and modern VPN that utilizes state-of-the-art cryptography and supports mesh networking. However by default it requires manual configuartion. As such adding a new client to the network would require the admin to update O(n<sup>2</sup>) client configurations each time they add a new client. [wg-dynamic](https://git.zx2c4.com/wg-dynamic/about/docs/idea.md) was a proposed WireGuard-native tool that would help with autoconfiguration, unfortunately development of this has gone stale. So here is a list of alternative tools instead.

## Table
| Feature\Software | License | VPN Technology | Free | Full Mesh | Auto conf | Devices | Supports Users | Allows full tunnel | Subnet Access | NAT traversal | Linux Client | Windows Client | MacOS Client | Android Client | iOS Client | OpenWRT Client | Custom DNS | Link |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Headscale | BSD | Wireguard | :white_check_mark: | :white_check_mark: | :white_check_mark: | Unlimited | :x: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :globe_with_meridians: | :globe_with_meridians: | :globe_with_meridians: | :globe_with_meridians: | :x: | :white_check_mark: | :white_check_mark: | https://github.com/juanfont/headscale |
| Innernet | MIT | Wireguard | :white_check_mark: | :white_check_mark: | :x: | Unlimited | :white_check_mark: | :white_check_mark: | :x: | :white_check_mark: | :white_check_mark: | :x: | :white_check_mark: | :x: | :x: | :x: |  | https://github.com/tonarino/innernet |
| Netbird | BSD | Wireguard | :white_check_mark: | :white_check_mark: | :white_check_mark: | Unlimited | :white_check_mark: | :white_check_mark: |  | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :x: | :x: | :white_check_mark: | :soon: | https://github.com/netbirdio/netbird |
| Netmaker | SSPL[:exclamation:<sup>1<sup>](#nmexplain1) | Wireguard | :white_check_mark: | :white_check_mark: | :white_check_mark: | Unlimited | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :globe_with_meridians: | :globe_with_meridians: | :globe_with_meridians: | :eight_pointed_black_star::snowflake: | :eight_pointed_black_star::snowflake: | :white_check_mark: | :white_check_mark: | https://github.com/gravitl/netmaker |
| RAIT | Apache | Wireguard | :white_check_mark: | :white_check_mark: |  | Unlimited |  | :white_check_mark: | :white_check_mark: |  | :white_check_mark: | :x: | :x: | :x: | :x: | :x: | :x: | https://gitlab.com/NickCao/RAIT |
| Tailscale | BSD [:exclamation:<sup>0<sup>](#tsexplain1) | Wireguard | :x::free: | :white_check_mark: | :white_check_mark: | Unlimited :two::zero: | :white_check_mark: :one: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :globe_with_meridians: | :globe_with_meridians::closed_lock_with_key: | :globe_with_meridians::closed_lock_with_key: | :globe_with_meridians: | :globe_with_meridians::closed_lock_with_key: | :white_check_mark: | :white_check_mark: | https://github.com/tailscale/tailscale |
| VxWireguard | MIT | Wireguard | :white_check_mark: | :white_check_mark: |  | Unlimited |  | :white_check_mark: | :white_check_mark: |  | :white_check_mark: | :x: | :x: | :x: | :x: | :x: | :x: | https://github.com/m13253/VxWireguard-Generator |
| Wesher | GPLv3 | Wireguard | :white_check_mark: | :white_check_mark: | :white_check_mark: | Unlimited | :x: |  |  |  | :white_check_mark: | :x: | :x: | :x: | :x: | :x: | :x: | https://github.com/costela/wesher |
| WGSD | Apache | Wireguard | :white_check_mark: | :white_check_mark: | :x: | Unlimited | :x: | :white_check_mark: | :x: | :white_check_mark: | :white_check_mark: | :x: | :x: | :x: | :x: | :x: | :x: | https://github.com/jwhited/wgsd |
| Vanilla WireGuard | GPLv2 | Wireguard | :white_check_mark: | :x: | :x: | Unlimited | :x: | :white_check_mark: | :white_check_mark: | :x: | :eight_pointed_black_star: | :eight_pointed_black_star: | :eight_pointed_black_star: | :eight_pointed_black_star: | :eight_pointed_black_star: | :eight_pointed_black_star: | :white_check_mark: | https://www.wireguard.com/repositories/ |
| ZeroTier | BSL[:exclamation:<sup>2<sup>](#nmexplain2) | SDN/NFV protocol | :x::free: | :white_check_mark: | :white_check_mark: | Unlimited | :white_check_mark: | :white_check_mark: |  | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :x: | :white_check_mark: | https://github.com/zerotier/ZeroTierOne |

  
 <sup>0</sup><a name="tsexplain1">Tailscale's client code is open source. Tailscale's control server code is entirely closed source (It's a SaaS product). There is however an open source server for this. See Headscale, which some clients work with.</a>  
 <sup>1</sup><a name="nmexplain1">Netmaker uses the [SSPL license](https://en.wikipedia.org/wiki/Server_Side_Public_License) (a modified version of [AGPL v3](https://en.wikipedia.org/wiki/GNU_Affero_General_Public_License)), which is not an "official" open source license according to the OSI.</a>  
 <sup>2</sup><a name="nmexplain2">ZeroTier uses the [BSL license](https://github.com/zerotier/ZeroTierOne/blob/master/LICENSE.txt), which is not an "official" open source license according to the OSI. It limits production usage, limits who can use the software and the purpose to use the software.</a>  

## Tailscale
There is open-source software, Headscale, to replace their control server allowing to you run and entirely open-source stack except for the Windows, MacOS and iOS clients.

## ZeroTier
ZeroTier markets proprietary tools, which are licensed under a Business Source License 1.1. While you do have access the source code you are not free to use it however you like. There is open-source software to replace their control server with your own.

https://github.com/pandada8/zt-panel

https://github.com/key-networks/ztncui

## Legend
- :free: Has free tier
- :three: Limited amount on free tier (e.g 3)
- :closed_lock_with_key: This software is closed source
- :credit_card: Paid version only
- :globe_with_meridians: Client can join as member of the full mesh
- :eight_pointed_black_star: Client can join as a 'spoke' off a node/gateway on the mesh
- :snowflake: Client can join the network but updates to the network are not automatically propgated to the client
- :soon: Developer claims the feature is coming soon
- [:exclamation:<sup>0<sup>](https://github.com/HarvsG/WireGuardMeshes/blob/main/readme.md#legend) Significant exception to the feature (should link to explanation)

## Disclaimer
 [WireGuard](https://wireguard.com/) is a registered trademark of Jason A. Donenfeld.
 
## Changes
Please help update this table by using issues or pull requests. You may find https://www.tablesgenerator.com/markdown_tables helpful (File -> paste table data)
