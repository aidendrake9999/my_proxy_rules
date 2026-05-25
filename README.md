# my_proxy_rules

Public rule files for personal proxy clients. This repository intentionally stores routing rules only.

It must not contain proxy nodes, UUIDs, private keys, passwords, REALITY short IDs, cookies, or subscription URLs.

## Mobile

Shadowrocket URL:

```text
https://raw.githubusercontent.com/aidendrake9999/my_proxy_rules/main/mobile/shadowrocket-routing.conf
```

Use Shadowrocket's Config/Rule mode after importing. `edgemirrors.com` is pinned to `VPS-GATEWAY`; local/China/UU Remote rules are direct.

## Mac

Mihomo/ClashBar rule-provider URL:

```text
https://raw.githubusercontent.com/aidendrake9999/my_proxy_rules/main/mac/local-direct-classical.yaml
```

See `mac/clashbar-snippet.yaml` for the local config block. The rule-provider uses `behavior: classical`.

## Layout

- `mobile/`: iPhone Shadowrocket rules.
- `mac/`: local Mac Mihomo/ClashBar rules and config snippet.
