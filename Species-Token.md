The species token gets replaced by the species of the character.

**Tags**
* `species`
* `s`

### Example usage

```yml
{@species} => "shark"
{@species} => "shark-morph"
```

The resulting output depends on what species has the major share on the character, and its percentile share. A character that is more than 75% one species is considered to be that species. Anything less than that (but still in majority) is considered a species-morph, and will have `-morph` appended to the majority species name.

| Data | Description |
| ---- | ----------- |
| `<anything>` | Ignored. |