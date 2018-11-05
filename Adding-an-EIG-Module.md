# Adding an EIG Module

Before adding a module, it may help to [understand how EIG Modules are loaded](https://github.com/mojoness/mojo-marketplace-wp-plugin/wiki/Understanding-EIG-Modules) into WordPress.

## Creating a New EIG Module

All modules should begin with the `endurance-wp-module-` prefix and should be namespaced under `bluehost`.

1. Create a new directory -- the exact location is personal preference.
2. Run `composer init`, setting the autoloader to include `bootstrap.php`.
```json
{
  "name": "bluehost/endurance-wp-module-SUPERAWESOMEMODULE",
  "description": "Example configuration for an Endurance Module.",
  "authors": [
    {
      "name": "First Lastname",
      "email": "first.lastname@endurance.com"
    }
  ],
  "autoload": {
    "files": [
      "bootstrap.php"
    ]
  }
}
```

3. In your development copy of `mojo-marketplace-wp-plugin`, modify the `composer.json` with a new object in `repositories` to reference your directory on the filesystem. The example below references modules from the WordPress root directory.

```json
{
  "type": "path",
  "url": "../../../endurance-wp-module-assets",
  "options": {
    "symlink": true
  }
}
```
4. In the `require` object, reference your new module @dev:
```json
"require": {
  ...
  "bluehost/endurance-wp-module-SUPERAWESOMEMODULE": "@dev"
  ...
},
```
5. Run `composer install` in the `mojo-marketplace-wp-plugin` repo to regenerate the autoloader to include your module.

## How to Release a Module:
1. Add the repository to Endurance Satis.
2. In `mojo-marketplace-wp-plugin`'s `composer.json`, remove the temporary symlink for the module in the repositories array and set a sensible version string for the module in the require object.
3. Version bump and release the plugin..