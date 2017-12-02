Transformation files can make use of lua scripts to create complex content based on characters and their current appearances. There are two main ways of using lua to extend your descriptions - the [[Lua Snippet Token]] and the [[Lua Script Token]]. 

Lua scripts are stored in the `Scripts` folder in the same directory as your transformation files, and can hold as many scripts as you want. Scripts must end with the `.lua` extension.

The current character and the transformation the string is in are passed to the script as two global variables - `character` and `transformation`. They are .NET objects, and how to access them is described on the [NLua](https://github.com/NLua/NLua/blob/master/README.md) homepage.

All lua code is executed in a restricted sandbox. If you encounter a function you cannot use, please open an issue here on GitHub.