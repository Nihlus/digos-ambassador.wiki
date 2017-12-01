The pronoun token gets replaced by a pronoun in a specified grammatical form. Its data is case-insensitive.

**Tags**
* `pronoun`
* `pr`

### Example usage

```yml
{@pronoun|subject} => "she"
{@pr|possessive} => "hers"
```

| Data | Description |
| ---- | ----------- |
| nothing | Defaults to subject form. |
| `Subject` | Subject form. |
| `SubjectVerb` | Subject form, with connective verb. |
| `Object` | Object form. |
| `PossessiveAdjective` | Possessive adjective form. |
| `PossessiveVerb` | Possessive form, with connective verb. |
| `Possessive` | Possessive form. |
| `Reflexive` | Reflexive form. |