This page covers what are the requirements for your project to get started using Phassets when your project is not tailored for any framework or other integration.

If you are already using Composer in your project, then simply run the following command:

```
composer require kattsoftware/phassets:0.2.0-beta
```

If you're not using Composer, then most probably you should run the above command at your project root. Now you should have a `vendor` dir.

## Prerequisites

In order to start using Phassets, you will need a **configurator** and obviously, the initial configuration. The configurator is a class implementing `Phassets\Interfaces\Configurator` interface for fetching Phassets' settings by using your own project setup.

For demonstration purposes, we will use the following configurator:

```php
<?php 

// MyConfigurator.php

use Phassets\Interfaces\Configurator;

class MyConfigurator implements Configurator
{
    private $config;

    public function __construct($config)
    {
        $this->config = $config;
    }

    public function getConfig($name, $index = null)
    {
        if ($index === null) {
            if (isset($this->config[$name])) {
                return $this->config[$name];
            }
        } else {
            if (isset($this->config[$name][$index])) {
                return $this->config[$name][$index];
            }
        }

        return null;
    }
}
```

Now create 2 dirs: `css` and `public_assets`. In the first, you should save your project's CSS stylesheets, and in the second you should get the deployed versions of them. Create in the `css` dir a sample file:

```css
/* style.css in your "css" dir */
body {
margin-left: 0;
font-size: 2em;
}
```

Now create a testing script to see Phassets in action:

```php
<?php 
 
require_once 'vendor/autoload.php';

use Phassets\Phassets;
use Phassets\Filters\CssCompactFilter;
use Phassets\Deployers\FilesystemDeployer;

require_once 'MyConfigurator.php';

// The following array holds Phassets' configuration
$phassetsConfig = array(
    'assets_source' =>  array(
        __DIR__ . DIRECTORY_SEPARATOR . 'css'
    ),
    'filters' => array(
        'css' => array(
            CssCompactFilter::class
        )
    ),
    'deployers' => array(
        'main' => FilesystemDeployer::class
    ),
    'filesystem_deployer' => array(
        'destination_path' => __DIR__ . DIRECTORY_SEPARATOR . 'public_assets',
        'base_url' => 'http://myweb.com/public_assets'
    )
);

// The actual Configurator instance
$configurator = new MyConfigurator($phassetsConfig);

// Instantiate the Phassets lib
$phassets = new Phassets($configurator);

/** @var \Phassets\Asset $styleFile The Asset object instance for style.css file */
$styleFile = $phassets->createAsset('style.css');

// work() fill put your file through all CSS filters, then use the main
// deployer, FilesystemDeployer, to manage the modified version of your asset;
// The filtering process won't happen again since the deployer will return a previously
// deployed version of the asset.
$phassets->work($styleFile);

// Outputs the minified CSS
echo $styleFile->getContents(); // body{margin-left:0;font-size:2em;}

// Outputs the deployed URL of asset
echo $styleFile->getOutputUrl(); // http://myweb.com/public_assets/style_1498758358.css

```

That's it! You just deployed your first CSS file using Phassets library. If you will check the `public_assets` dir you will notice that the deployed version of the CSS file can be found there.

You just used the [[CssCompact filter|CssCompact-Filter]] to compress and minify the CSS file, and in the end, the [[Filesystem deployer|Filesystem-Deployer]] for saving on your server disk the minified version of the CSS file; if you will execute the flow once again, there will be no contents for your asset object; instead, the URL of the deployed version will be set right away, since the CSS file was previously deployed.

Now you should go back to [[Getting Started|Getting-Started]] page and continue with the next sections, where you will find out other **deployers**, **filters** and many more!