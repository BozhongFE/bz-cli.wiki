配置命令行工具

## command

```bash
bz config set <key> <value>
bz config delete <key>
bz config list [--json]
```

### cli config

```bash
bz config set config /xxx/xxx.json
```

```json
{
  "global": {
    "XXX_XXX_COM": "http://xxx.xxx.com",
  },
  "htmlblock": {
    "url": "cms => htmlblock => publish url"
  }
}
```