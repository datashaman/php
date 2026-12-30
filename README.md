# php

A Docker image for PHP-FPM with Composer included.

It takes the official `php:<version>-fpm` image, adds the `composer` command, and clears the entrypoint so that you can run any command directly.

## Build

```sh
make build                    # PHP 7.4 by default
make build PHP_VERSION=8.4
```

This tags the image `datashaman/php:<version>`. `make push` uploads it to Docker Hub.

## Use

```sh
docker run --rm -v "$PWD":/app -w /app datashaman/php:8.4 composer install
```

No extra PHP extensions are installed. The default version, 7.4, no longer gets security fixes, so pass a newer one for anything current.
