The lua script token is a special token which takes a filename as an argument, and executes it as lua code. The token is then replaced by the return value of the script.

See the [[Lua in Transformations]] page for more information.

**Tags**
* `script`
* `sc`

### Example usage

```yml
{@script|calculateFavouriteColour.lua} => "neon blue"
```

| Data | Description |
| ---- | ----------- |
| nothing | Will produce an error at runtime. The data is required. |
| `<filename>` | Executes the given filename. |