# Example of "composer.json" file for project
```json
{
    "type": "project",
    "minimum-stability": "dev",
    "prefer-stable": true,
    "repositories": [
        {
            "type": "composer",
            "url": "https://packages.drupal.org/8"
        }
    ],
    "require": {
        "chmez/d8": "dev-master",
        "composer/installers": "1.4.0",
        "doctrine/annotations": "1.4.*",
        "drupal-composer/drupal-scaffold": "2.5.1",
        "drush/drush": "~8.0",
        "slowprog/composer-copy-file": "0.2.1",
        "sozarch/bootstrap-sass": "3.3.7"
    },
    "require-dev": {
        "drupal/console": "~1.0"
    },
    "scripts": {
        "post-install-cmd": [
            "DrupalComposer\\DrupalScaffold\\Plugin::scaffold",
            "SlowProg\\CopyFile\\ScriptHandler::copy"
        ],
        "post-update-cmd": [
            "SlowProg\\CopyFile\\ScriptHandler::copy"
        ]
    },
    "extra": {
        "installer-paths": {
            "core": [
                "drupal/core"
            ],
            "modules/contrib/{$name}": [
                "type:drupal-module"
            ],
            "profiles/contrib/{$name}": [
                "type:drupal-profile"
            ],
            "themes/contrib/{$name}": [
                "type:drupal-theme"
            ],
            "sites/all/libraries/{$name}": [
                "type:drupal-library"
            ]
        },
        "enable-patching": true,
        "patchLevel": {
            "drupal/core": "-p2"
        },
        "copy-file": {
            "vendor/sozarch/bootstrap-sass/scss/_variables.scss": "profiles/contrib/d8/themes/custom/d8_theme/sass/"
        }
    }
}
```