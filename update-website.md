All applies to https://www.mppmu.mpg.de/bat/. Changes require an account at the mpp.

New
===

* Open `home.php`, add a news item, and potentially comment out older items
* send out an email to registered users in `email.list`
* in `pages/release-list.php`: update latest version, and add new array as for 0.9.4
* rename current file to previous version in `docs`
* upload latest manual and quick start guide (right version on title page?) to `docs`
* update date in `docs.php`

Old
===

* On web server, navigate to the `pages` directory, and check `releases.php`
* upload tarball to `source`
* change permission as
```bash
chmod g+w BAT-0.9.4rc2.tar.gz
chgrp BAT BAT-0.9.4rc2.tar.gz 
```
* create a new directory `BAT-0.9.4rc2`
