## Download

#### From github
See the [releases page](https://github.com/eigan/mediasort/releases).

#### Package manager
- [Aur](https://aur.archlinux.org/packages/mediasort/)
- [Composer](https://packagist.org/packages/eigan/mediasort) `composer global require eigan/mediasort`

## Requirements

### Linux
Currently not tested on Mac and Windows, but please try it out.

### PHP 7
```
php -v
```

### Phar
Probably already installed, but some setups doesn't have it, like Synology _([see installation instructions](https://github.com/eigan/mediasort/wiki/Synology))_.

```
php -i | grep "Phar-based phar archives => enabled"
```

### Exif
Probably already installed, but you will have to enable it if this command gives no output:

```
php -i | grep exif
```

Look for `;extension=exif.so` in your php.ini file and remove the semicolon.

