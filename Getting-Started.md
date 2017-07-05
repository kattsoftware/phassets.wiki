Phassets is an asset management PHP library, made of different components, each being installable via [Composer](https://getcomposer.org/). This approach will help you to install only the needed functionalities by your project.

The main component, `kattsoftware/phassets`, is the only one required to start using Phassets:

```
composer require kattsoftware/phassets:>=0.2.0-beta
```

To start using Phassets, please go through the next sections to make the library fit your needs:

1. Are you using a framework/integration?
   * No, [[I'm not using any PHP framework/integration|[Integrations]-No-framework-integration]].
   * Yes, [[I'm using CodeIgniter|[Integrations]-CodeIgniter-integration]].
   * Yes, [[I'm using Symfony|[Integrations]-Symfony-integration]].
2. [[How does Phassets work]]
3. What is a _[[filter|Filters]]_ and a list of available filters
    * [[CSSCompact filter|CSSCompactFilter]]
    * [[JSqueeze filter|JSqueezeFilter]]
    * [[LessCompiler filter|LessCompilerFilter]]
    * [[ScssCompiler filter|ScssCompilerFilter]]
4. What is a _[[deployer|Deployers]]_ and a list of available deployers
    * [[Filesystem deployer||FilesystemDeployer]]
    * [[AmazonS3 deployer|AmazonS3Deployer]]
5. What is a _[[Logger|Logging]]_ and why you should use one
6. What is a _[[CacheAdapter|Caching]]_ and why you should use one
7. [[FAQ|FAQ]]