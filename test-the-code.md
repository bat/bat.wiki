unit tests
==========

1. `./configure --enable-debug` to see more warnings. Eliminate anything that comes up. Note this only applies to one compiler. Another compiler might still show other warnings. clang shows more warnings than gcc, try both!
1. Enable all extra packages; e.g., `./configure --disable-static --enable-debug --with-cuba=download --enable-roostats --enable-parallel`
1. `make distcheck` runs the unit tests, and make sure all the files needed to build are in the tarball. Some unit tests are run only if extra packages are enabled!
1. Now `make clean`, configure for speed (without `--enable-debug`), and `make && make install``
1. Build all examples: ``cd examples/ && make``
1. Run a select few, we want to cover simple marginalization, mcmc, integration, some root macros. Always look at the console output and the pdf files.
```bash
./basic/poisson/runPoissonCounting
cd ./advanced/polynomialfit/ && root -b -q CreateData.C && ./asymmErrorsFitterExample
cd ../advancedGraphFitter/ && root -b -q graphFitterAdvancedExample.C
```
The last example is the example from the paper on BAT http://arxiv.org/abs/0808.2552, and also used in the p value paper http://arxiv.org/abs/1011.1674.

Performance test suite
======================

Finally, run the MCMC tests. Note that it uses the installed version of BAT.
```bash
cd benchmarks/PerfTestSuite
make
time ./runTestSuite
```
Be prepared for a lot of plots and output files. Set the precision inside `runTestSuite.cxx`: `kDetail` takes a good half an hour on a fast single-core machine. To test the output etc, use `kCoarse`, that runs in 30s. Afterward `make resclean` to remove old plots.

Afterwards, look at `results.html` in your webbrowser. Anything beyond `acceptable`? 

Zip up the files with `make web`, then you can copy it to the BAT web page, create a new subdirectory like `0.9.4` for the release in `perfSuite`, move the tarball, unpack, and you have a static page with all the results. Change the permissions of the directory
```bash
chmod g+rw 0.9.4
chmod o+rx 0.9.4
```
and make sure every file inside is writable by the `BAT` group `chmod g+w *`