* go to `doc/`, run `make manual`
* create tar ball `tar -czf doc.tgz manual/html/ manual/BAT-manual.pdf ref-guide/html/
* move the tarball to `docs/refman` on the server
* each one should be in a subdirectory for the relative links to work `./ref-guide/html, ./manual/html`
* unpack `tar xafv doc.tgz`

**TODO update**

* `mv html html-0.9.4`
* change ownership `bash ../../chmodbat.sh html-0.9.4.tgz`, `bash ../../chmodbat.sh html-0.9.4/`
* `rm latest; ln -s html-0.9.4 latest`
