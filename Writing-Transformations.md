Writing transformations for Amby's TF module is a somewhat contradictory work, in that you're working to create as specific descriptions as possible while being as vague and generic as you can. In a nutshell, the transformation system is based on a simple collection of bodypart-by-bodypart descriptions, where each bodypart is transformed into a specific species.

**Cheat Sheet**
* [[Tokens]]
* [[Verifying Transformations]]
* [[Species|Species File]]
* [[Bodypart|Bodypart File]]

Authoring content for this system means writing a collection of these descriptions, one for each bodypart of the species you'd like to add. Each bodypart lives in its own file under a folder named after the species, and has a set of strings in it that run through a preprocessor before being displayed to the user. Templates for these files can be found [here](https://github.com/Nihlus/digos-ambassador/tree/master/digos-ambassador/Content/Transformations/Templates). There's also a template species that's used for user's default appearances, which is available [here](https://github.com/Nihlus/digos-ambassador/tree/master/digos-ambassador/Content/Transformations/Species/template). It doesn't include all bodyparts, but gives an overview of how a species should be constructed.

A species is made up of a species file and a collection of bodypart files. All bodyparts are optional, but each species can only have a single instance of each bodypart - that is, two files that describe the face are not allowed, but you can omit the face altogether.

For detailed information about the layout of the files, please refer to their respective pages.

You can name the bodypart files anything you want to, but it is recommended to stick with the bodypart names. It makes organization easier.

Let's have a quick look at an example file.

```yml
part: Face
species: template
description: "Transforms the target's face into a blank template."
default_base_colour: "grey"
is_nsfw: false
shift_message: "{@target}'s face flattens and smooths out."
grow_message: "{@target}'s blank, featureless face reshapes slightly."
single_description: "{@f|Their} face is simple and unassuming."
uniform_description: null
```

As you can see, each part is made up of a set of strings, plus some metadata.

The strings that describe different things in the bodyparts pass, as mentioned, through a preprocessor before they are shown to the user. In this preprocessor, special tokens in the text are replaced with more contextually relevant or specific information, such as pronouns, colours, or biological sex. For more detailed information on tokens, as well as a list of available ones, please refer to the [[Tokens]] page.

Once you feel done with your species, open an issue or pull request with it to put it out for review. Happy writing!