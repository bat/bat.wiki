1. `./configure --enable-debug` to see more warnings. Eliminate any that come up. Note this only applies to one compiler. Another compiler might still show other warnings.
1. Enable all extra packages; e.g., `./configure --disable-static --enable-debug --with-cuba --enable-roostats`
1. `make distcheck` runs the unit tests, and make sure all the files needed to build are in the tarball. Some unit tests are run only if extra packages are enabled!
1. Now `make clean`, configure for speed (without `--enable-debug`), and `make && make install``
1. Build all examples: 
   ```bash
   cd examples/
   make
   ```
1. Run the MCMC unit tests.
