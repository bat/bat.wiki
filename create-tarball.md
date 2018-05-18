
# Preparing a release tarball

The procedure to prepare compilation after checking out the package
from the git repository is:

1. Run `autogen.sh` or `autoreconf -fvi`
   It will create the configure script as well as all Makefile.in files
   based on configure.ac and Makefile.am's

   In case autoreconf (v 2.64) complains about missing directory `config`:
   remove/comment out '-I config -I m4' from the command in the autogen.sh file.

2. Run `./configure`
   It will prepare the compilation based on the system setup.
   See `./configure --help` for configuration options. Don't do that in out-of-source builds!

3. Run `make` to compile BAT

4. Run `make install` to install BAT
   Note: Occasionally problems occur when reinstalling BAT. Old files from previous
   BAT versions may persist. It is useful to remove all files in
   $(BATDIR)/lib and $(BATDIR)/include before installing.

5. Run `make check` for some unit tests. In case threads are enabled,
   `OMP_NUM_THREADS=1 make check` will be much faster.

Release notes
-------------

Edit `doc/releasenotes.md`

Update the version
-------------------

Only raise the version number just before making the tarball to be distributed
outside the community of developers. The version number has to be changed in the
following files:
```
configure.ac
doc/quickstart/quickstart.tex
doc/releasenotes.md
doc/Doxyfile
```
Check for occurences of the version string using `grep` or `ack-grep`.

Also update the version of the library in `Makefile.am` in `src, models/base, models/mtf`, don't blindly synchronize with with the setting in `configure.ac`; the numbers have a different meaning.
    

When making the version for the public release also provide new release notes
in `doc/releasenotes.md`. They can be copied over to the release on github later.

Important
-------------

During the `make dist` the whole `examples` directory is
copied. Therefore, prior to running `make dist` you have to make sure
that none of the examples' directories contains object or executable
files, makefile (the `Makefile.in` files should stay there) and also no
files with results of running the example (e.g. .log, .txt,
.ps). Otherwise these will be distributed in the tarball. Two ways to make sure this doesn't happen is to commit all changes, then

1. `rm -rf examples && git checkout HEAD -- examples`,
2. or do a fresh clone into say `/tmp` 

Create the tarball
-------------------

The changes in the `configure.ac` only take effect after running `autogen.sh` script
described above. To make the release tarball, run

    make distcheck

for a build **in the source directory**. It will fail for out-of-source build. A successful `distcheck`  will create directory `BAT-x.x` where x.x is the version number. All needed
files will be copied into it and then the directory will be compressed (.tar.gz).

Check that no useless files are included with

    tar taf BAT-x.x.tar.gz

File size is 1.2 MB for 0.9.4

