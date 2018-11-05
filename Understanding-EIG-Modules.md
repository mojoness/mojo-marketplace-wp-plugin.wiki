# Intro

In the evolving, Mojo Marketplace WordPress Plugin, we've taken a modern, modular and extendable route to register code into WordPress environments that can be programmatically and manually controlled by users and systems.

Note that throughout `mojo-`, `eig-`, `endurance-` and `bluehost-` are admittedly haphazardly used due to growing pains, and should all be taken to signify the same parent company.

# How It Works

0. During plugin release, a `composer install` is run, creating autoloader files and pulling in composer dependencies -- which include EIG modules.
1. A request is made to WordPress, firing Core hooks.
2. The `mojo-marketplace-wp-plugin` is loaded during `do_action('plugins_loaded')`. WordPress loads plugins alphabetically, so the plugin loads somewhere in the middle of the sequence.
3. In `mojo-marketplace-wp-plugin/mojo-marketplace-wp-plugin.php` (the main plugin file), the composer autoloader is required and run. This isn't attached to an action hook, but is effectively running during `plugins_loaded`.
4. Each EIG module defines a bootstrap.php that is explicitly set to autoload, so when the main plugin's autoloader fires, each module's bootstrap.php is loaded -- again outside the hook cascade, but these files are effectively run during `plugins_loaded`.
5. In the boostrap.php for each module, the module is registered with the module loader module using `eig_register_module()`. Most modules should be registered in `do_action('after_theme_setup')` and before the `do_action('init')` hook.
6. In `bluehost/endurance-wp-module-loader`, the loader runs on `do_action('after_theme_setup')` with a priority of `100`.
7. Any code in a module that is instantiated via `bootstrap.php` can now access the WordPress Action Hook system, starting with `init`.

# Hooks available to modules:
* `init` (first available)
* `wp_loaded`
* `admin_menu`
* `admin_init`
* etc

# Hooks not available to modules
* `plugins_loaded`
* `set_current_user`
* `setup_theme`
* `after_theme_setup`