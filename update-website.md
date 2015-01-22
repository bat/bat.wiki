mpp webserver
--------------

All applies to https://www.mppmu.mpg.de/bat/. Changes require an account at the mpp.

* Open `home.php`, add a news item, and potentially comment out older items
* in `pages/release-list.php`: update latest version, and add new array as for 0.9.4
* in `docs`, rename current file to previous version: `mv BAT-intro.pdf BAT-intro-0.9.3.pdf && mv BAT-quickstart.pdf BAT-quickstart-0.9.3.pdf`
* upload latest manual and quick start guide (right version on title page?) to `docs`: `scp doc/introduction/introduction.pdf mpp:/path/to/bat/docs/BAT-intro.pdf`
* update date in `docs.php`
* add news item in `home.php`

email announcement
------------------

* open `email.list` in spreadsheet application
* copy first column with mail addresses
* open new email in thunderbird
* paste addresses into BCC
* send to bat email address
* set `reply-to` to bat email address
* wait for bounces from old mail address, remove them from `email.list`, add them to `email.list.removed`
