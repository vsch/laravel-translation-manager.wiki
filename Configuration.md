The config file `app/config/packages/laravel-translation-manager/config.php` has comments that provide a description for each option. Note that when `admin_enabled` is set to `false` then translation management is limited to editing existing translations all other operations have to be done through the command line. Ideally, this option needs to be dynamic based on user privileges so that translators cannot delete translations or administer translations but admins can. See [Installation: step 8](Installation#step8).

By default the primary locale is `en`. The primary locale determines what language is used for the source text for the translate button in the edit pop-up and can be changed in the web interface for the current session. When editing the text for the primary locale a button in the edit pop-up allows you to convert the text of the key to a default value (change . - _ to spaces, capitalize first letter of each word) that way you can generate descent placeholder text to continue development and replace it with more meaningful value later.

By default the configuration will load all translations found in the standard Laravel locations. In the table below {vendor}, {package}, {locale}, {group} are placeholders for their corresponding values referring to vendor name, package name, locale string and translation group. The translation group will consist of optional sub-directory tree and the file name, allowing you to organize your translation files.

|Location|Description|
|--------|-----------|
|`/resources/lang/{locale}/{group}.php`|Standard project translation files|
|`/resources/lang/vendor/{package}/{locale}/{group}.php`|Package translation override files.|
|`/workbench/{vendor}/{package}/resources/lang/{locale}/{group}.php`|Translation files for packages that you are developing in the current project. Laravel 4.2 style but the directory layout updated to version 5 standard. These will have a group prefix of `wbn:` in the database and web interface to distinguish them from the standard Laravel package namespaces.|
|`/vendor/{vendor}/{package}/resources/lang/{locale}/{group}.php`|Translation files for packages that are dependents of your project. By default no translation files are loaded from this section. You will need to edit the configuration file for the 'vendor' section and list the packages you want to include in the 'include' array in the form 'vendor/package'.  These will have a group prefix of `vnd:` in the database and web interface to distinguish them from the standard Laravel package namespaces|

The default configuration file also has entries for two packages whose translation files' location and naming convention does not follow Laravel conventions and require more tweaking to allow import/export of their language files. These non-standard layouts can only be included in the `wbn:` or `vnd:` prefixed namespaces.

## Modifying the default Views

If you published the views to your project in [Installation: step 11](Installation#step11) then you can customize them to your liking. The package view directory also contains a `layouts/master.blade.php` file for a default layout. The intent is for you to provide your own master layout that the index.blade.php will extend so it can match your site's style.
