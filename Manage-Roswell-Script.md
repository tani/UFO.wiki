UFO has `apt` style sub commands,

`install <package-url>` and `remove <package-name>` ,`update <package-url>`
## Install

```
$ ufo install <package-url>
$ ufo install https://example.com/sample.ros
$ ufo install gist://ta2gch/repl.ros
$ ufo install file://~/hello.ros
```
## Uninstall

```
$ ufo remove <package-name>
$ ufo remove repl
$ ufo remove hello
```

## Update
```
$ ufo update <package-url>
$ ufo update gist://ta2gch/repl.ros
$ ufo update file://~/hello.ros
```