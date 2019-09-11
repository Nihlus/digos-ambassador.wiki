The species file is a very simple metadata file. If a species has a parent species, it will count as it when generating species descriptions.

Optional fields can be omitted from the file.


```yml
parent: null
name: template
description: "A featureless blank slate."
author: Amby
```

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| `parent` | [[Species\|Species File]] | no | Holds the name of the parent species. |
| `name` | string | yes | The name of the species. Must be unique among the available species. |
| `description` | string | yes | Holds a short description of the species, which will be shown to the user when listing available species. |
| `author` | string | yes | The name of the person who wrote this species. |