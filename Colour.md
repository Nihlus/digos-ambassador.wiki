Colours are composed of simple strings that get parsed into a shade and a shade modifier. The system works based off of a strict set of known colours and modifiers in order to ensure that colours are colours, and don't include garbage data.

A complete list of shades is available [here](https://github.com/Nihlus/digos-ambassador/blob/master/digos-ambassador/Database/Appearances/Shade.cs).

A complete list of shade modifiers is available [here](https://github.com/Nihlus/digos-ambassador/blob/master/digos-ambassador/Database/Appearances/ShadeModifier.cs).

A colour string is simple - first, an optional modifier, followed by a required shade. For example, 

```yml
"bright white"
"fluorescent green"
"dull slate grey"
"battleship grey"
```

are all valid colour strings.