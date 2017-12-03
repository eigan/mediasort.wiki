
```sh
git clone https://gitlab.com/eigan/mediasort.git
cd mediasort
composer install --no-dev

php -d="phar.readonly=0" bin/build.php
chmod 755 mediasort.phar
mv mediasort.phar /usr/local/bin/mediasort
```