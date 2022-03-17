In the dev branch watchwin.py is an improved version of watchwin-basic.py from Part 3 of the blog series on GDB Python API and Tui Windows. It adds the feature listed at the end of the blog. Here is the inbuilt help from GDB.


    (gdb) help watch
    Add variables to the TUI Window watch.
    watch variable-list
        Variables will be greyed out when they go out of scope.
        Changes to values while stepping are highlighted in blue.
    watch hex [on|of] variable-list
        Toggle display of a variable in hex. Add if not already in the watch window.
    watch del variable-list
        Delete variables from the watch window.
    watch clear
        Clears all variables from the watch window.
    watch type [on|off]
        Toggle display of the variable type and indicator: static(=), global(^) or argument(*).
    (gdb) 




