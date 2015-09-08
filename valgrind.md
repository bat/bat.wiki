ROOT produces a lot of memory leaks and valgrind complains about many many ``Conditional jump or move depends on uninitialised value(s)``. To avoid this, use the suppression file that comes with root:

    valgrind --suppressions=$ROOTSYS/etc/valgrind-root.supp --log-file=valgrind.log ./runTestSuite

It is useful to inspect the log with a GUI, for example with `alleyoop`. For it to be able to find the source code, run it like this

    alleyoop -R ~/workspace/bat

where `bat` is the top source directory. I started to add more suppression rules to those that ROOT ships by default and put them [[here|valgrind-suppression-file]]. Save them in a file `more-rules.supp` and use them like above 

    valgrind --suppressions=$ROOTSYS/etc/valgrind-root.supp --suppressions=more-rules.supp --log-file=valgrind.log ./runTestSuite

Or create a `~/.valgrindrc` and save your default options there
```
--memcheck:leak-check=full
--suppressions=$ROOTSYS/etc/valgrind-root.supp
--suppressions=/home/beaujean/workspace/bat/tools/valgrind.supp
```
then the actual call is shorter

    valgrind --log-file=valgrind.log ./runTestSuite