The bodypart file holds descriptive data about a bodypart when it has been transformed into a species.

Optional fields can be omitted from the file.

```yml
part: Face
species: template
description: "Transforms the target's face into a blank template."
default_base_colour: "grey"
default_pattern: null
default_pattern_colour: null
is_nsfw: false
shift_message: "{@target}'s face flattens and smooths out."
grow_message: "{@target}'s blank, featureless face reshapes slightly."
single_description: "{@f|Their} face is simple and unassuming."
uniform_description: null
```

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| `part` | [[Bodypart\|Bodypart File]] | yes | Holds the name of the bodypart that this file describes |
| `species` | [[Species\|Species File]] | yes | Holds the name of the species the part belongs to. |
| `default_base_colour` | [[Colour]] | yes | Holds the default base colour of the bodypart. |
| `default_pattern` | [[Pattern]] | no | Holds the name of the default pattern that's on the part. |
| `default_pattern_colour` | [[Colour]] | no | Holds the default colour of the default pattern. |
| `is_nsfw` | boolean | yes | Sets whether or not the bodypart contains NSFW content. |
| `shift_message` | string | yes | Holds the message that is displayed to the user when an existing bodypart shifts into this one. |
| `grow_message` | string | yes | Holds the message that is displayed to the user when this bodypart is added where none existed. |
| `single_description` | string | yes | Holds the description of the bodypart. This description is used when the bodypart is either nonchiral, or if the species between the chiral parts differ. |
| `uniform_description` | string | no | Holds the description of the bodypart. This description is used when the species between chiral parts do not differ. |

A note about chiral parts: some bodyparts are chiral, meaning that they have a corresponding part on the left- or right-hand side - arms, legs, ears, eyes, etc. These parts can be independently transformed, and as such have to be independently described. This is what the single and uniform descriptions do - if the part is a chiral part, you should include both a single and a uniform description string.