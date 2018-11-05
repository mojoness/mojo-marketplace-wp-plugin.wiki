# Testing Undeployed EIG Modules

At some point, you will likely need to test a module that isn't yet available on the Endurance Satis or Packagist.

1. Clone the module repo to local.
2. Open the Main Plugin composer.json, and symlink the directory into the `repositories` array.
3. Add `"bluehost/endurance-wp-module-MYMODULE": "@dev"` to the `require` object.
4. Run `composer install` to regenerate the composer autoloader.