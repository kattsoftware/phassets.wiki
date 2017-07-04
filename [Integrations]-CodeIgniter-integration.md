This page covers what are the requirements for your project to get started using Phassets when your project is built on CodeIgniter 3 framework.

## Installation

1. Run the following [composer](https://getcomposer.org/) commands in your **application** dir:

```
composer require kattsoftware/phassets:0.2.0-beta
```

```
composer require kattsoftware/phassets-codeigniter-integration:0.0.1-beta
```

Now you should have the following folder: `/application/vendor/kattsoftware/`.

Note: If you will install any external components for Phassets using composer, you must run the composer commands at the level of `application` folder as well.

2. Copy the CodeIgniter-related files to your `application` folder

Go to `/application/vendor/kattsoftware/phassets-codeigniter-integration/application/` and copy from there the config file, the library file and the helper files to your main `application` folder, in their own folders. You should now have the following structure:

```
<project_root>/application/config/phassets.php
<project_root>/application/libraries/PhassetsLib.php
<project_root>/application/helpers/phassets_helper.php
```

3. Enable the composer autoload

Edit your `config.php` file by searching the following line:

```php
$config['composer_autoload'] = FALSE;
```

Change it to `TRUE`.

## Usage

In order to use Phassets library, all you have to do is to load the Phassets helper:

```php
$this->load->helper('phassets');
```

We recommend doing so by autoloading it through `/config/autoload.php`.

If you are opening the `phassets.php` config file, you will notice that the default assets source folders are `<project_root>/application/assets/js` and `<project_root>/application/assets/css`. You may add there your assets or you may modify this setting.

For now, we will create the following `style.css` file in the `css` folder:

```css
/* style.css in your "css" dir */
body {
    margin-left: 0;
    font-size: 2em;
}
```

We will use the [[Filesystem deployer|Filesystem deployer]] for your deploying this stylesheet and [[CssCompact filter|CssCompact filter]] for minifying your CSS. 

Because of this, deployed versions of this asset will live inside the following folder: `<project_root>/public`. If you want to change this destination, just look over `destination_path` setting, from `filesystem_deployer`. If not, ensure you have created the `public` folder at the root of your project.

Now you are all set! Just open some view file and use the following code:

```php
<?php echo css('style.css') ?>
```

The above call will create a `<link>` tag, pointing to the deployed version of `style.css`. The contents of this file will be something like:

```css
body{margin-left:0;font-size:2em;}
```

> Default configuration file `phassets.php` is using `base_url()`, which is available only if you enable the `url` helper from CodeIgniter.

That's it! You just deployed your first CSS file using Phassets. If you will check the `public` folder you will notice that the deployed version of the CSS file can be found there.

You just used the [[CssCompact filter|CssCompact-Filter]] to compress and minify the CSS file, and in the end, the [[Filesystem deployer|Filesystem-Deployer]] for saving on your server disk the minified version of the CSS file.

Now you should go back to [[Getting Started|Getting-Started]] page and continue with the next sections, where you will find out other **deployers**, **filters** and much more!