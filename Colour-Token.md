The colour token gets replaced by a colour from the part that it's in.

**Tags**
* `colour`
* `c`

### Example usage

```yml
{@colour} => "dull grey"
{@colour|base} => "dull grey"
{@colour|pattern} => "neon green"
```

| Data | Description |
| ---- | ----------- |
| nothing | Defaults to the base colour of the part. |
| `base` | Replaces the token with the base colour of the part. |
| `pattern` | Replaces the token with the pattern colour of the part. |