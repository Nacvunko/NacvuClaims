# Commands and configuration

| Command | Purpose |
|---|---|
| `/nclaim`, `/nunclaim` | Claim or release current chunk |
| `/ncreate`, `/nrename`, `/ncolor` | Territory identity |
| `/nadd`, `/nremove`, `/ntrust`, `/nuntrust`, `/nleave` | Membership |
| `/nborder`, `/nflags`, `/nmenu` | Borders and menus |
| `/ninfo`, `/nlist`, `/nmembers`, `/nchunks` | Territory information |
| `/nsethome`, `/nhome`, `/ndelete` | Home and territory management |
| `/nchunkadd <player> <amount>` | Admin allowance |
| `/nacvuclaims reload` | Reload configuration |
| `/nacvuclaims lang` | Language selection |

Permissions: `nacvuclaims.use` (everyone), `nacvuclaims.admin` and `nacvuclaims.bypass` (operators).

Default allowance: 6 chunks; one additional chunk per 600 online seconds; automatic maximum 400. Optional 3D protection uses Y -64 through 319 by default. Configure `claims`, `particles`, `action-bar`, `maps` and `updates` in config.yml.

To enable update checks, set `updates.version-url` to a public plain-text version endpoint and `updates.download-url` to the release page.
