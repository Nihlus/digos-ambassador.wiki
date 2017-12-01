The fluent pronoun token gets replaced by a pronoun in a specific form, selected by its gender-neutral equivalent. Its data is case-insensitive.

**Tags**
* `fluent`
* `f`

### Example usage

```yml
{@f|Their} => "her"
{@f|Themselves} => "herself"
```

| Data | Description |
| ---- | ----------- |
| nothing | Defaults to subject form. |
| `they` | Subject form. |
| `they are` | Subject form, with connective verb. |
| `them` | Object form. |
| `their` | Possessive adjective form. |
| `they have` | Possessive form, with connective verb. |
| `theirs` | Possessive form. |
| `themselves` | Reflexive form. |