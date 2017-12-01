The lua snippet token is a special token which takes inline lua code as an argument, and executes it. The token is then replaced by the return value of the code.

See the [[Lua in Transformations]] page for more information.

**Tags**
* `snippet`
* `lua`
* `sn`

### Example usage

```yml
{@lua|return "yoyo"} => "yoyo"
```

| Data | Description |
| ---- | ----------- |
| nothing | Will produce an error at runtime. The data is required. |
| `<code>` | Executes the given code. |