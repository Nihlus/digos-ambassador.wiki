The fluent pronoun token gets replaced by the biological sex of the character.

**Tags**
* `sex`

### Example usage

```yml
{@sex} => "female"
```

The output depends on what sort of gendered bodyparts the character has, following this table. 

| Penis | Vagina | Result |
| ----- | ------ | ------ |
| no | no | sexless |
| yes | no | male |
| yes | yes | herm |
| no | yes | female |

| Data | Description |
| ---- | ----------- |
| `<anything>` | Ignored. |