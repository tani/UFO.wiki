UFO has a 2 sub commands,`addon-install`,`addon-remove`.

## Inatall Addons
```
$ ufo addon-install <addons-url>
$ ufo addon-install gist://ta2gch/repl.ros
$ ufo addon-install file:///path/to/ufo/direcotry/addon/extension/build.ros
```

## Uninstall Addons
```
$ ufo addon-remove <addon-name>
$ ufo addon-remove repl
$ ufo addon-remove build
```

## Usage for Addons
```
$ ufo <addons-name>
$ ufo repl
$ ufo build hoge.ros
```