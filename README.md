# DSH
DSH anything

```javascript
function main(config, profileName) {
  const dns = config.dns || (config.dns = {});

  // 命中 DIRECT 时，用国内可达的 DNS 解析真实 IP
  dns["direct-nameserver"] = ["223.5.5.5", "119.29.29.29"];
  dns["direct-nameserver-follow-policy"] = false;

  // 同时把 opencode.ai 的直连规则放回最前面
  const rules = Array.isArray(config.rules) ? config.rules : [];
  config.rules = [
    "DOMAIN-SUFFIX,opencode.ai,DIRECT",
    ...rules.filter(r => r !== "DOMAIN-SUFFIX,opencode.ai,DIRECT"),
  ];

  return config;
}

```
