# Installation

This guide will walk you through the process of installing the `bingx-php` package in your project. The recommended method of installation is through Composer.

## Requirements

Before you begin, make sure your development environment meets the following requirements:

*   PHP 8.1 or higher
*   [Composer](https://getcomposer.org/)
*   (Optional) Laravel 8, 9, 10, or 11 for integration

## Composer Installation

To add the `bingx-php` package as a dependency to your project, run the following command in your project's root directory:

```shell
composer require tigusigalpa/bingx-php
```

This command will download the package and its dependencies, and it will also configure the autoloader for you.

## Laravel Integration

If you are using the Laravel framework, the package provides a service provider for seamless integration.

### Publish Configuration

To customize the package's configuration, you can publish the configuration file using the following Artisan command:

```shell
php artisan vendor:publish --tag=bingx-config
```

This will create a `config/bingx.php` file in your project, which allows you to configure your API credentials and other settings.

## Next Steps

Once the package is installed, you are ready to configure it. Please proceed to the **[Configuration](https://github.com/tigusigalpa/bingx-php/wiki/Configuration)** page for detailed instructions on how to set up your API keys and other options.
