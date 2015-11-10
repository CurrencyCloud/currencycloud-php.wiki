# Developing SDK

## Publishing to Packagist

Packagist is service used by Composer to manage libraries and dependencies.

* Go to https://packagist.org/packages/submit
* Paste link of this repository and click `Check`
* After check phase is complete, click on `Submit`

That's it, the library is available on Packagist

## Configure Packagist as a service

In order for Packagist to detect new tags and changes in repository faster, you can configure it as a GitHub service.

* Open settings of this repository
* Select `Webhooks & services`
* Click on `Add service` and choose `Packagist`
* Input your password when prompted
* Paste API token that can be retrieved from Packagist under `Settings`

After you save settings, all changes to this repository will be detected by Packagist.

## Publishing new version

This section assumes that you have configured Packagist as a service.

* Tag version with `git tag -a`
* Push tags

And that's it, your new tag is available on Packagist.

## Additional information

For additional information about Packagist, tagging new versions and updating packages check https://packagist.org/about