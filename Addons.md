UFO has some preinstall Addons.
# Manage CommonLisp Project on Github
schemes is `gh://`.
and you can use `install` and `update` ,`remove` sub commands.

```
$ ufo install gh://ta2gch/cl-pov
$ ufo update gh://ta2gch/cl-pov
$ ufo remove cl-pov
```

# Generate Roswell Script or CommonLisp Project
subcommand is `init`.

- `ufo init <file-name>` generate temprate of Roswell Script
- `ufo init -p <project-name>` generate temprate of CommonLisp Project

`-p` option ask you 4 parameters, _author_, _email_, _licese_, _description_.
