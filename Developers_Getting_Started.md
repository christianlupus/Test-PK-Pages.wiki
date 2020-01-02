# Source Code Structure

PartKeepr's directory structure mostly follows the [Symfony Best
Practices](http://symfony.com/doc/current/best_practices/creating-the-project.html).

## Frontend

Currently, all frontend code resides in
[src/PartKeepr/FrontendBundle/Resources/public/js](https://github.com/partkeepr/PartKeepr/tree/sf2migration/src/PartKeepr/FrontendBundle/Resources/public/js).

If you are using the [dev environment](http://symfony.com/doc/current/cookbook/configuration/environments.html), changes to the files should be immediately be visible.

For the [prod environment](http://symfony.com/doc/current/cookbook/configuration/environments.html), you need to [re-generate your environment](Developers_Re-generating_the_environment) in order to rebuild the cache.

## Backend

We use one bundle per major functionality in PartKeepr. This is in
contrast to the [Symfony2 best
practices](http://symfony.com/doc/current/best_practices/business-logic.html)
where all logic resides in one **AppBundle** bundle.

The reason for that is that the code base is so large, that the
structure would become quickly confusing.

## Environments

Please read the [Symfony2
Environments](http://symfony.com/doc/current/cookbook/configuration/environments.html)
documentation.

### prod Environment

The prod (=production) environment which the user runs PartKeepr as. The
JavaScript code is combined and minified, caches are in place and the
system should have the best performance.

This is also the default environment which is called when the user
enters the **web/** directory.

### dev Environment

The dev environment is used by developers. Caching is little and JS
files aren't combined or minified to make debugging easier. Verbose
logging will take place.

You can enter the dev environment by calling **web/app_dev.php**.

### test Environment

The test environment is used for unit testing.

### setup Environment

This is a stripped-down environment with little bundles for the setup
procedure, just enough to use controllers and YAML parsing. This
environment also uses an its own
[SetupAppKernel](https://github.com/partkeepr/PartKeepr/blob/sf2migration/app/SetupAppKernel.php).

### setup_test environment

The setup_test environment is used to test the config given by the user
within the setup and executes all setup actions. This has been done in
order to keep the existing configuration until the setup is complete.

## Making Changes

When you make changes to the code, especially the configuration or the
javascript files, you might need to [re-generate your
environment](Developers_Re-generating_the_environment "wikilink").
