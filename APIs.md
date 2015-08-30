UFO provide some APIs.
if you want to use it in your Roswell Script,write 
```
(ql:quickload :ufo)
```
in head of your file.

## APIs
### `UFO:UFO (subcommand &rest args)`
same as `ufo` command.
```lisp
(ufo:ufo "install" "gh://takagi/clake")
```

***

### `UFO:DOT-UFO (pathspec)`
return path to .ufo/<pathspec> direcotry.
```lisp
(ufo:dot-ufo #p"addon") ;=> #p"/home/user/.ufo/addon"
```

***

### `UFO:DOT-ROSWELL (pathspec)`
return path to .roswell/<pathspec> directory.
```lisp
(ufo:dot-roswell #p"bin") ;=> #p"/hoem/user/.roswell/bin"
```