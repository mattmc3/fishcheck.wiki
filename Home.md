# Welcome to the FishCheck wiki!

[FishCheck](https://github.com/mattmc3/fishcheck) is a script analysis tool for [Fish Shell](https://fishshell.com) scripts. This wiki holds all the long form descriptions of warnings and suggestions it outputs. If you get this output:

```console
> fishcheck myscript.fish
FCE1001 (error): 'test' command expects '=', not '=='.
file: myscript.fish (line 3)
if test "$foo" = foo && test "$bar" == bar
                                    ^^
```

and it's too terse or you're not sure whether it applies, you can find more details in this wiki.

## List of checks

| check      | severity | description                                                     |
| ---------- | -------- | --------------------------------------------------------------- |
| [[FC1000]] | error    | Fish syntax error. Unable to parse script.                      |
| [[FC1001]] | warning  | Run fish_indent                                                 |
| [[FC1002]] | error    | Use '#!/usr/bin/env fish' for Fish's shebang                    |
| [[FC1003]] | error    | test command does not support '=='                              |
| [[FC1004]] | error    | Found bash-ism ';then'                                          |
