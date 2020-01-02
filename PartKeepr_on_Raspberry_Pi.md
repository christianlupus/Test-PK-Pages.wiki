PartKeepr can run on a Raspberry Pi. Note that the **information below
is outdated**; please read
[APC_Metadata_Caching](APC_Metadata_Caching "wikilink") for running
PartKeepr on your Raspberry Pi.

## Raspberry Pi

PartKeepr 0.76 was tested on a Raspberry Pi Model B running on Apache
and mod_php 5.6. It's very slow and it's not recommended to run
PartKeepr 0.76 on such slow hardware.

## Raspberry Pi 2

PartKeepr 0.76 was tested on a Raspberry Pi 2 running on Apache and
mod_php 5.6. It's not very fast, but usable.

Initial login to PartKeepr may take a while. As soon as data is cached,
logins should become faster.

In order to achieve best performance, you should ensure that:

  - Ensure your
    [max_execution_time](http://php.net/manual/en/info.configuration.php)
    is set to 120 seconds or higher, this is required for the setup.
  - [Opcache](http://php.net/manual/en/opcache.configuration.php#ini.opcache.enable)
    enabled
  - PHP-APCu installed and enabled with both
    [cache.dunglas](https://github.com/partkeepr/PartKeepr/blob/master/app/config/parameters.php.dist#L122)
    and
    [cache.doctrine](https://github.com/partkeepr/PartKeepr/blob/master/app/config/parameters.php.dist#L132)
  - Ensure you don't have [xdebug](http://xdebug.org/) installed - it
    slows down PHP and is only used for debugging.
  - Using a fast SD card (Class 10 or better)

Loading a page with 50 parts takes about 3-4 seconds. Without opcache
and APC, load times for a page with 50 parts takes about 9 seconds.---
title: PartKeepr on Raspberry Pi
permalink: /PartKeepr_on_Raspberry_Pi/
---

