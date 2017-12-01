Along with Amby's main code, there's a small utility application which can be used to verify the syntax of transformation files. You can grab a binary release from the [releases](https://github.com/Nihlus/digos-ambassador/releases) page, or you can compile it yourself.

Usage is simple - any of these invocations are valid:

```bash
./DIGOS.Ambassador.Tools --verify /path/to/directory
./DIGOS.Ambassador.Tools --verify /path/to/file.yml
```

If all goes well, you should get a message telling you so. If not, the tool will print the exact place it encountered a fault, along with an error message. They might be a little cryptic, so have a look at the line and column it points to.

![All is well](https://i.imgur.com/5j38Hdb.png)
All is well.

![A failed result](https://i.imgur.com/Gmmj0va.png)
A failed result.