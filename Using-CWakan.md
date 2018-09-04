CWakan takes one or more files as input over command line arguments.
Every file will be executed in the the same environment and from left to right.
>E.g.: `./wakan file1.wk file2.wk`
This will first ececute `file1.wk` and subsequently `file2.wk`.

This means that every variable created in the global scope of a file, which was executed previously, can still be accessed in a file executed later on. This might be intendet as to separate parts of the code from others. To avoid any interference you might want consider using separate scopes: `E -> { E }`. 

The software doesn't currently offer any additional options. Should that change, this entry will be updated.