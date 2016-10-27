* go to `doc`, run `doxygen`
* create tar ball `tar -czf ref-guide-html-0.9.4.tgz ref-guide/html`
* build the manual, it links to the reference guide `cd manual && doxygen && cd latex && make pdf`
* tar the manual `tar -czf manual-html-1.0rc2.tgz html/`
* move both tarballs to `docs/refman` on the server
* each one should be in a subdirectory for the relative links to work `./ref-guide/html, ./manual/html`
* unpack `tar xafv html-0.9.4.tgz`
* `mv html html-0.9.4`
* change ownership `bash ../../chmodbat.sh html-0.9.4.tgz`, `bash ../../chmodbat.sh html-0.9.4/`
* `rm latest; ln -s html-0.9.4 latest`
