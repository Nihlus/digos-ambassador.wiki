The species file is a very simple metadata file.

```yml
parent: null
name: template
description: "A featureless blank slate."
```

`parent` is an optional field and can be omitted. It holds the name of the parent species, if any. If a species has a parent species, it will count as it when generating species descriptions.

`name` is required. It is the name of the species, and it must be unique among the available species.

`description` is required. It holds a short description of the species, which will be shown to the user when listing available species.