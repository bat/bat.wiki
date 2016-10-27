* go to `doc`, run `doxygen`
* create tar ball `tar -xzf html-0.9.4.tgz ref-guide/`
* move it to `docs/refman` on the server
* unpack `tar xafv html-0.9.4.tgz`
* `mv html html-0.9.4`
* change ownership `bash ../../chmodbat.sh html-0.9.4.tgz`, `bash ../../chmodbat.sh html-0.9.4/`
* `rm latest; ln -s html-0.9.4 latest`
