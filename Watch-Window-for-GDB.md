In the dev branch [watchwin.py](https://github.com/StevenLwcz/gdb-python-blog/blob/dev/watchwin.py) is an improved version of watchwin-basic.py from [Part 3 of the blog series on GDB Python API and Tui Windows](https://stevenlwcz.github.io/2022/03/06/The-Gdb-Python-API-For-Tui-Windows-Part-3.html). It adds the features listed at the end of the blog. Here is the inline help from GDB.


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

To use, download the Python program, create a GDB command file **myapp-gdb.gdb**. GDB will auto load files in this format <sup>1</sup>.

    so watchwin.py
    tui new-layout debug1 watch 1 src 2 status 0 cmd 1
    layout debug1

GDB will go into TUI mode and display the watch window. Add some variables with

    (gdb) watch var1 var2 ...

You can also add the `watch` command to your .gdb file. However only variables which are in scope can be added. So you need to make sure the application is running first.

    b main
    r
    so watchwin.py
    tui new-layout debug1 watch 1 src 2 status 0 cmd 1
    layout debug1
    watch var1 var2 ..

One trick to automatically watch variables which are initially out of scope is to use a GDB temp breakpoint and the break point command hook.

    b main
    tb 73
    command 2
    watch var10 var11
    end

When line 73 is executed then any variables which you know will be in scope will displayed. When a variable goes out of scope, it will be greyed out and if it comes back into scope will restored with the new value.

I did consider allowing variables which were not in scope to be allowed in advance with `watch`. However this lets one add typedef names and so on which don't have values and so cause exceptions to be thrown. Looking at the Python APIs there is not a way to find in advance what all the possible valid symbols are. The GDB docs admit to the same. You have the same experience with `print` and `display`. The best approach is robust user validation only allowing variable names and hence this can only be done for ones in scope of the Python Symbol APIs from the particular frame GDB is in.

---
1: [GDB Basic Setup](https://github.com/StevenLwcz/gdb-python/wiki/Gdb-Basic-Setup).


    



